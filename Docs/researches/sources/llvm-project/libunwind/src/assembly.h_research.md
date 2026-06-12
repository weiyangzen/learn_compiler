# Research: sources/llvm-project/libunwind/src/assembly.h

## Purpose

`assembly.h` centralizes assembler portability macros used by libunwind's `.S` files. It abstracts object-format symbol names, function annotations, weak aliases, visibility, no-exec-stack directives, PowerPC descriptors, and target feature notes.

## Important APIs and Data Structures

Key macros include `SYMBOL_NAME`, `DEFINE_LIBUNWIND_FUNCTION`, `WEAK_ALIAS`, `EXPORT_SYMBOL`, `HIDDEN_SYMBOL`, `SYMBOL_IS_FUNC`, and `NO_EXEC_STACK_DIRECTIVE`. Target-specific constants define PowerPC save-area offsets, RISC-V integer/floating load-store mnemonics, AArch64 GNU property bits, BTI landing instructions, and AIX csect/descripter emission via `DEFINE_LIBUNWIND_FUNCTION_AND_WEAK_ALIAS`.

## Control Flow

The header selects macro definitions based on platform and object format: Apple, ELF, Windows/MinGW/MSVC, AIX, and selected CPU families. AArch64 emits GNU property notes when BTI, PAC, or GCS defaults are active. Non-AArch64 ARM emits EABI attributes for PAC/BTI. Unsupported targets fail at preprocessing time.

## Dependencies

It depends on compiler predefined macros such as `__ELF__`, `__APPLE__`, `_WIN32`, `_AIX`, `__powerpc64__`, `__riscv`, `__CET__`, and ARM feature macros. CET support includes `<cet.h>` when available.

## Integration Points

Both `UnwindRegistersSave.S` and `UnwindRegistersRestore.S` include this header. Its symbol and alias rules must match the C/C++ declarations in `libunwind_ext.h`, `config.h`, and exported ABI names.

## Risks

Assembler syntax differs sharply across formats; a small macro change can break multiple targets. Visibility and weak-alias mistakes can export hidden internals or fail to provide public ABI aliases. AArch64 property notes must match emitted instructions or loaders may enforce incompatible branch-protection behavior.

## Test and Build Signals

The primary signal is successful assembly/linking of libunwind for supported object formats. Runtime tests indirectly validate the aliases by calling public `unw_*` symbols and reaching the hidden `__unw_*` implementations.
