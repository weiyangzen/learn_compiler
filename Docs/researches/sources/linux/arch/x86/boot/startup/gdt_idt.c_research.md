# Research: sources/linux/arch/x86/boot/startup/gdt_idt.c

## Purpose
Builds the earliest GDT and IDT state used by x86_64 startup before the normal descriptor-table infrastructure is safe to use.

## Important APIs/Data Structures
- `bringup_idt_table` is a page-aligned temporary exception table for early CPU bring-up.
- `startup_64_load_idt` optionally installs a VMM Communication Exception handler and loads the temporary IDT.
- `startup_64_setup_gdt_idt` loads the startup GDT, reloads data segments, and then installs the temporary IDT.

## Control Flow
The startup path first calls `startup_64_setup_gdt_idt`, which locates the statically built GDT page, loads it, reloads DS/SS/ES, and picks a `#VC` handler if AMD memory encryption support is built in. It then delegates to `startup_64_load_idt`, which populates only the VC entry when needed and finally loads the bring-up IDT.

## Dependencies
Depends on low-level descriptor helpers, the architecture `gdt_page`, and the SEV `vc_no_ghcb` entrypoint when AMD memory encryption is enabled.

## Integration Points
Used directly by early x86_64 startup assembly before virtual addresses and runtime IDT infrastructure are established. It is the descriptor-table bridge between head assembly and the main kernel’s later `idt_table` handoff.

## Risks
Only a tiny subset of exception handling is available here, so unexpected traps during early bring-up can still be fatal. The file also relies on uninstrumented code because the normal IDT setup path is not safe this early.

## Test/Build Signals
Build signal is successful position-independent startup compilation. Runtime signal is surviving early x86_64 bring-up and, for SEV guests, being able to field an initial `#VC` before the full GHCB path is ready.
