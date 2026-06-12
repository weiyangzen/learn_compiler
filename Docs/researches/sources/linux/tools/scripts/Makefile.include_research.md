# Research: sources/linux/tools/scripts/Makefile.include

## Purpose

`Makefile.include` provides shared build plumbing for Linux tools: output directory handling, compiler/tool defaults, LLVM and cross-compile selection, warning flags, quiet command formatting, and recursive descent helpers.

## Important APIs/Data Structures

`allow-override` sets tool variables only when the user did not provide environment or command-line values. `OUTPUT`, `COMMAND_O`, and `objtree` model out-of-tree builds from `O=`. `EXTRA_WARNINGS` centralizes warning flags. `CC`, `AR`, `LD`, `CXX`, `STRIP`, `HOSTCC`, `HOSTLD`, and LLVM utility variables are selected here. `CLANG_CROSS_FLAGS` derives clang target, sysroot, prefix, and gcc-toolchain options. `quiet`, `Q`, `QUIET_*`, and `descend` implement terse output.

## Control Flow

The file first validates and canonicalizes output directories. It accumulates warnings, resolves toolchain variables based on `LLVM` and `CROSS_COMPILE`, detects clang, adjusts flags for clang cross builds or older make behavior, and defines quiet/verbose command macros based on `V` and silent make flags.

## Dependencies

It depends on GNU make features, shell commands, compiler probing, `grep`, `which`, and `realpath`. It assumes surrounding Makefiles define targets that use the exported variables and command macros.

## Integration Points

Many `tools/` subdirectories include this file before defining targets. The SPI tools Makefile uses it for output handling, compiler defaults, and quiet link messages. It also cooperates with `tools/build/Makefile.include` through exported variables.

## Risks

Toolchain detection is sensitive to `LLVM`, `CROSS_COMPILE`, and environment overrides. Out-of-tree builds fail immediately if the requested directory does not exist. The warning set can expose legacy code issues, and conditional suppression for older make/GCC combinations may not cover all host environments.

## Test/Build Signals

Downstream tools builds reveal success through correct quiet output and object placement under `OUTPUT`. `make V=1` should show full commands; silent mode should suppress them. Invalid `LLVM` values intentionally produce an error.
