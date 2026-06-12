# Research: sources/llvm-project/flang/lib/Optimizer/Dialect/Support/KindMapping.cpp

## Purpose
`KindMapping.cpp` maps Fortran intrinsic kind values to LLVM storage sizes or floating-point type IDs, and tracks default kind values for character, complex, double precision, integer, logical, and real types.

## Important APIs and Data Structures
- Command-line options `-kind-mapping` and `-default-kinds` provide process-level default mapping strings.
- `fir::KindMapping` constructors initialize mappings from an MLIR context, mapping string, and default kind list.
- Lookup APIs include `getCharacterBitsize`, `getIntegerBitsize`, `getLogicalBitsize`, `getRealTypeID`, `getComplexTypeID`, `getRealBitsize`, and `getFloatSemantics`.
- Serialization APIs include `mapToString`, `defaultsToString`, and `toDefaultKinds`.
- Default-kind APIs include `defaultCharacterKind`, `defaultComplexKind`, `defaultDoubleKind`, `defaultIntegerKind`, `defaultLogicalKind`, and `defaultRealKind`.
- Internal maps key on `(intrinsic-code, kind)` pairs, with integer-like maps storing bit sizes and real/complex maps storing `llvm::Type::TypeID`.

## Control Flow
Parsing walks compact strings such as intrinsic code plus kind plus colon plus value. Codes `a`, `i`, and `l` parse integer bit sizes; codes `r` and `c` parse floating-point keyword names such as `Float`, `Double`, `FP128`, or `PPC_FP128`. Missing explicit mappings fall back to defaults: integer-like kinds scale bytes to bits, while real-like kinds map common byte sizes to LLVM floating type IDs and otherwise default to float.

Default kinds are set either from a provided six-element array or from generic frontend defaults. `toDefaultKinds` parses serialized default strings using codes `a`, `c`, `d`, `i`, `l`, and `r` and stores them in a fixed order. Lookup helpers route through `doLookup` so explicit mappings override defaults.

## Dependencies
The file depends on `KindMapping.h`, MLIR LLVM dialect includes, LLVM IR type IDs and floating semantics, and LLVM command-line support.

## Integration Points
`FIRContext.cpp` serializes/deserializes `KindMapping` into module attributes. FIR type utilities use kind mapping to compute logical/character bit sizes, real widths, floating semantics, ISO C descriptor type codes, and stable type-name strings. Lowering and runtime interfaces rely on these decisions to match target ABI expectations.

## Risks
- Bad mapping strings can report fatal errors during construction, so invalid driver inputs may terminate compilation.
- `mapToString` iterates dense maps, so output order may not be stable even though contents are equivalent.
- `parseInt` parses into signed `int` before assigning to unsigned result, limiting accepted values and requiring care for overflow.
- Defaults must contain exactly six entries when provided as an array; malformed default strings are fatal.
- Unsupported floating type IDs hit `llvm_unreachable`.

## Test/Build Signals
Build coverage is through `FIRDialectSupport`. Tests should cover explicit integer/logical/character bit mappings, real and complex keyword mappings, fallback defaults, default-kind serialization and parsing, malformed map diagnostics, and module attribute round trips through `FIRContext`.
