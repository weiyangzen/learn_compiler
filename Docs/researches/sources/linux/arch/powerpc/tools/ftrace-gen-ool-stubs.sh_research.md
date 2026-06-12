# Research: sources/linux/arch/powerpc/tools/ftrace-gen-ool-stubs.sh

## Purpose
This generator counts patchable-function-entry relocations in `vmlinux.o` and emits assembly reserving out-of-line ftrace trampoline stub space for PowerPC text and init-text sections.

## Important APIs/data structures
- Inputs:
  - builtin reserved text-stub count
  - `CONFIG_64BIT` marker
  - `objdump` path
  - `vmlinux.o`
  - output assembly path
- Relocation type selection:
  - `R_PPC64_ADDR64` for 64-bit
  - `R_PPC_ADDR32` otherwise
- Derived counts:
  - `num_ool_stubs_total`
  - `num_ool_stubs_inittext`
  - `num_ool_stubs_text`
  - `num_ool_stubs_text_end`
- Generated symbols/sections:
  - `.tramp.ftrace.text`
  - `.tramp.ftrace.init`
  - `ftrace_ool_stub_text_end_count`
  - `ftrace_ool_stub_text_end`
  - `ftrace_ool_stub_inittext_count`
  - `ftrace_ool_stub_inittext`

## Control flow
- Chooses the relocation string based on 32/64-bit mode.
- Uses `objdump -r -j __patchable_function_entries -d` and `grep` to count all patchable entries and those belonging to `.init.text`/`.text.startup`.
- Computes how many extra non-init stubs must live at the end of kernel text beyond the built-in reserve.
- Emits a small assembly source with `.space` reservations sized by those counts.

## Dependencies
- `objdump`, `grep`, POSIX shell arithmetic, and here-doc output.
- Assumes `vmlinux.o` contains the `__patchable_function_entries` section and predictable relocation names.
- Uses asm macros from headers included by the generated file, such as `SYM_DATA` and `FTRACE_OOL_STUB_SIZE`.

## Integration points
- Called from `arch/powerpc/tools/Makefile` to create `vmlinux.arch.S`.
- Supports PowerPC ftrace range-extension mechanics by reserving link-time stub storage.

## Risks
- Counting logic is based on relocation names and section-name matches; toolchain output changes can skew stub counts.
- If reserve sizing is wrong, later ftrace calls may exceed branch range or waste text-end space.

## Test/build signals
- Build signal is successful generation of valid assembly.
- The emitted count symbols are later consumed by link/runtime ftrace code to size stub pools.
