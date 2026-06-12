# Research: sources/llvm-project/compiler-rt/lib/builtins/int_lib.h

## Purpose
Primary internal configuration header for compiler-rt builtins. It centralizes ABI attributes, visibility/alias helpers, assumptions, standard includes, type definitions, utility declarations, and MSVC builtin shims.

## Important APIs/Data Structures
Defines `COMPILER_RT_ABI`, `AEABI_RTABI`, `ALWAYS_INLINE`, `NOINLINE`, `NORETURN`, `UNUSED`, `COMPILER_RT_ALIAS`, symbol string helpers, and prototypes for common runtime helpers such as parity and division functions. It includes `int_types.h` and `int_util.h`.

## Control Flow
Preprocessor branches select ARM EABI calling conventions, target alias syntax for ELF/Mach-O/Windows/UEFI/SPIR-V, kernel/hosted include sets, and MSVC replacements for CLZ/CTZ/overflow builtins.

## Dependencies
Depends on compiler target macros and standard headers (`float.h`, `limits.h`, `stdbool.h`, `stdint.h`) or kernel-specific system headers. It also depends on local `int_types.h` and `int_util.h`.

## Integration Points
Nearly every C builtin in this set includes `int_lib.h` directly or indirectly. Its ABI macros decide exported symbol calling convention and alias behavior.

## Risks
A small macro change can alter public ABI, symbol names, or target buildability. The MSVC shim and platform alias branches need broad target coverage.

## Test/Build Signals
Build signal is successful compiler-rt builtins compilation on all supported platforms. Tests are mostly compile/link tests validating symbols, aliases, ARM EABI calls, MSVC fallback builtins, and freestanding kernel include paths.
