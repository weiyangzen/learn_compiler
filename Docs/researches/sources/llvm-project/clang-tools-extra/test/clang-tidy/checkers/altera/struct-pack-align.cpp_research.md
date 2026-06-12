# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/altera/struct-pack-align.cpp

## Purpose
Tests `altera-struct-pack-align`, diagnosing inefficient struct padding and non-recommended alignment for FPGA memory access.

## Important APIs/Data Structures
Defines multiple `struct` layouts with fields of different sizes and optional `__attribute__((packed))` and `__attribute__((aligned(N)))` annotations, plus templates and empty structs. Representative declarations: `struct error {`; `char a;`; `double b;`; `char c;`; `struct error_packed {`.

## Control Flow
The file moves from structs needing both packing and alignment, through already-packed or badly aligned structs, to success cases, template suppression, instantiation suppression, and empty-struct handling. The source has 118 lines, 25 CHECK directives, and 9 warning-expectation lines, so its behavior is primarily specified by lit assertions rather than executable runtime output.

## Dependencies
Self-contained C++ test run by `%check_clang_tidy` with `-header-filter=.*`. RUN lines: `RUN: %check_clang_tidy %s altera-struct-pack-align %t -- -header-filter=.*`

## Integration Points
Validates both warnings and fix-its that append or rewrite GNU-style struct attributes after the closing brace. The report scope is limited to this listed file and any direct local fixture relationship visible from its includes or path.

## Risks
Layout calculations must match Clang's record layout for padding and empty records. Fix-its can misorder or duplicate attributes if existing attributes are not handled carefully.

## Test/Build Signals
Build/test signal is the lit RUN command count (1) for clang-tidy. Fix-it behavior is asserted by 7 `CHECK-FIXES` lines. Diagnostic behavior is asserted by 25 total CHECK lines.
