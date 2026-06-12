# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/altera/kernel-name-restriction.cpp

## Purpose
Tests `altera-kernel-name-restriction`, warning when an included OpenCL kernel source filename is exactly a reserved name such as kernel, verilog, or vhdl with a `.cl` extension.

## Important APIs/Data Structures
The only APIs are preprocessor include directives and test fixture headers under `Inputs/kernel-name-restriction`, including uppercase variants selected by `-DUPPERCASE`. Includes: `#include "KERNEL.cl"`, `#include "vERILOG.cl"`, `#include "VHDL.cl"`, `#include "kernel.cl"`, ...

## Control Flow
The default branch checks banned names with mixed case and paths, then verifies no warnings for other filenames, `.h` files, substrings, and directories named like banned `.cl` files. The uppercase branch repeats the banned-name check with differently capitalized include names. The source has 55 lines, 9 CHECK directives, and 9 warning-expectation lines, so its behavior is primarily specified by lit assertions rather than executable runtime output.

## Dependencies
Uses `%check_clang_tidy` twice with include paths into the local input directory and optional `UPPERCASE` preprocessor mode. RUN lines: `RUN: %check_clang_tidy %s altera-kernel-name-restriction %t -- -- -I%S/Inputs/kernel-name-restriction` | `RUN: %check_clang_tidy -check-suffix=UPPERCASE %s altera-kernel-name-restriction %t -- -- -I%S/Inputs/kernel-name-restriction/uppercase -DUPPERCASE`

## Integration Points
Exercises preprocessor callback behavior for include-name diagnostics rather than AST matching. The companion input headers make includes resolvable while preserving the exact include spelling under test. The report scope is limited to this listed file and any direct local fixture relationship visible from its includes or path.

## Risks
Case-insensitive matching must apply to the basename and extension only. Directory components that contain reserved names must not be mistaken for forbidden kernel source filenames.

## Test/Build Signals
Build/test signal is the lit RUN command count (2) for clang-tidy. Diagnostic behavior is asserted by 9 total CHECK lines.
