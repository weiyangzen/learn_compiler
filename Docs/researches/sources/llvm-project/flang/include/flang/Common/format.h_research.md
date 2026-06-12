# Research: sources/llvm-project/flang/include/flang/Common/format.h

## Purpose
This file contains a standalone Fortran format validator and token parser used by compiler and runtime code.

## Important APIs/Data Structures
Important APIs and data structures visible in this file include:
- `type template`
- `type FormatMessage`
- `type FormatValidator`
- `type Token`
- `type Reporter`
- `type TokenKind`
- `function AddOverflow`
- `function __builtin_add_overflow`
- `function MulOverflow`
- `function __builtin_mul_overflow`
- `function CHECK`
- `function Check`

## Control Flow
Validation advances through a hand-written tokenizer, checks edit descriptors and control constructs, reports errors or warnings through the caller callback, and tracks nested parentheses and early-exit requests.

## Dependencies
Direct source dependencies include:
- `"Fortran-consts.h"`
- `"enum-set.h"`
- `<cstring>`
- `<limits>`

## Integration Points
This file integrates as foundational `Fortran::common` infrastructure used by parser, evaluate, runtime, decimal conversion, and offload-aware code.

## Risks
The parser is standalone and manually maintains token state, nesting, overflow checks, and diagnostic suppression; small grammar changes can affect runtime and compiler validation together.

## Test/Build Signals
Build/test signals are successful compilation of direct users, existing Flang unit/regression tests touching this API, and platform-specific builds when the file contains preprocessor or offload/device branches.
