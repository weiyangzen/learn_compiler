# Research: sources/linux/arch/x86/lib/Makefile

## Purpose
Defines how the x86 architecture support library is built, including generated decoder tables, config-conditional object selection, and a few sanitizer/coverage exceptions for low-level routines.

## Important APIs/Data Structures
- `lib-y`, `lib-$(CONFIG_...)`, and `obj-y` lists determine which low-level helpers are linked into the x86 library or objects.
- `inat_tables_script`, `inat_tables_maps`, and the `inat-tables.c` rule generate opcode-attribute tables for the instruction decoder.
- `KCOV_INSTRUMENT_delay.o`, `KCSAN_SANITIZE_delay.o`, and `CFLAGS_REMOVE_delay.o` are build-policy knobs for `delay.o`.

## Control Flow
- The file first disables problematic instrumentation for delay code, then defines the generated `inat-tables.c` dependency chain.
- Object inclusion branches on `CONFIG_X86_32`, `CONFIG_X86_CX8`, `CONFIG_GENERIC_CSUM`, `CONFIG_ARCH_HAS_COPY_MC`, `CONFIG_INSTRUCTION_DECODER`, and related feature toggles.
- 32-bit and 64-bit builds diverge substantially: 32-bit pulls in atomic/checksum/string emulation objects, while 64-bit adds page copy, user copy, checksum wrappers, compare-exchange emulation, and BHI support.

## Dependencies
- Depends on the kbuild environment, `arch/x86/tools/gen-insn-attr-x86.awk`, and `arch/x86/lib/x86-opcode-map.txt`.

## Integration Points
- Controls build visibility for nearly every file in this work item.
- The generated `inat-tables.c` feeds `inat.c`, which in turn feeds `insn.c` and `insn-eval.c`.
- Sanitizer exceptions protect delay-loop semantics from recursion and noisy coverage.

## Risks
- A wrong object list or config condition silently drops critical low-level functionality for a given architecture variant.
- Generated table rules are a single point of failure for the instruction decoder stack.
- Instrumentation changes on low-level assembly-adjacent code can create recursion, timing distortion, or unusable coverage.

## Test/Build Signals
- Kbuild itself is the main signal: missing objects or generator failures surface at compile/link time.
- `clean-files := inat-tables.c` confirms the decoder tables are generated artifacts rather than checked-in sources.
