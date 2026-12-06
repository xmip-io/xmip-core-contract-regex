# xmip-core-contract-regex

The regular-expression content contract, a technology of
[xmip-core-contract](https://github.com/xmip-io/xmip-core-contract).

Two claims. **Well-formedness is a given**: the Stream is UTF-8 text, and one
that is not fails at the byte where decoding stopped. **Conformance once a
pattern is bound**: every Stream is held to it.

A pattern binds in the scope the `scope` setting says: `whole`, the
entire text anchored at both ends, or `lines`, every non-empty line anchored
at both ends, each departure naming its line. Through the C ABI (application
binary interface), whose `load` carries one string, `lines:<pattern>` is per
line and anything else whole. The syntax is the `regex` crate's: finite
automata, no backreferences, linear in the input, so an operator's pattern
cannot stall a Location.

## The declaration

`src/declaration.rs`: `SETTINGS`, `reference`, the pattern the text matches,
and `scope`, `whole` (the default) or `lines`, and `NAME`, `regex`, the word
a Validate step's `format` names it by ([Adding a
contract](../doc/adding-a-contract.md#the-declaration)).

## Verification

The included workflow is manual-only and calls the versioned shared workflow at
`xmip-io/.github@v1`.
