# Research: sources/linux/tools/net/sunrpc/xdrgen/generators/union.py

## Purpose
`union.py` generates C definitions, public declarations, encoder/decoder functions, and max-size macros for XDR discriminated unions.

## Important APIs/Data Structures
The module handles `_XdrUnion`, `_XdrCaseSpec`, `_XdrDefaultSpec`, `_XdrBasic`, `_XdrString`, and `_XdrVoid`. It uses `public_apis`, `big_endian`, and `get_header_name()` to select declarations, endian-specific case templates, and macro names.

## Control Flow
Definitions emit an open union template, the discriminant, each case arm, optional default arm, and close. Decoders and encoders emit discriminant handling and then case/default arms; boolean discriminants use a special if-style path that avoids default-case warnings. Max-size joins the union symbolic width into `<HEADER>_<union>_sz`.

## Dependencies
It depends on templates under `templates/C/union`, shared generator helpers, and AST metadata. Case-arm support is limited mostly to basic, string, and void arms.

## Integration Points
All non-lint subcommands dispatch `_XdrUnion` nodes here. Big-endian pragmas from `xdr_ast` alter generated switch case handling for discriminants.

## Risks
Unsupported arm declaration types can trigger assertions or missing output. Boolean discriminant handling only emits the TRUE case body and relies on template behavior for the false/default path.

## Test/Build Signals
Union tests should cover normal discriminants, big-endian discriminants, default arms, void arms, string arms, and boolean discriminants for both encoder and decoder generation.
