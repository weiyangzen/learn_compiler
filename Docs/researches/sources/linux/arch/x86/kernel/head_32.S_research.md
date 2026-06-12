# Research: sources/linux/arch/x86/kernel/head_32.S

## Purpose
Contains the earliest 32-bit assembly bootstrap for both boot and secondary CPUs. It clears BSS, copies boot parameters, creates and enables the first page tables, normalizes CPU control registers, builds the early CPU-identification snapshot, installs temporary exception handlers, and finally calls the first C entry point.

## Important APIs/Data Structures
- `startup_32` is the boot-CPU entry that begins with physical addressing and loads the bootstrap GDT and stack.
- `startup_32_smp` and `.Ldefault_entry` are the shared bring-up path for APs after the trampoline hands them off.
- `early_idt_handler_array`, `early_idt_handler_common`, and `early_ignore_irq` provide the temporary fault/interrupt path used before the real IDT exists.
- Data symbols such as `initial_page_table`, `initial_pg_pmd`, `initial_pg_fixmap`, `swapper_pg_dir`, `initial_stack`, and `initial_code` define the static early-memory layout.
- The included `verify_cpu.S` fragment is part of the control-flow path that sanitizes CR4/EFER capability assumptions.

## Control Flow
The BSP enters `startup_32`, loads a minimal GDT, establishes flat segments and a temporary stack, clears `.bss`, copies boot params and command line out of low memory, optionally saves OLPC firmware page tables, calls `mk_early_pgtbl_32()`, seeds the fixmap mapping, and falls into the shared path. That shared path clears paging temporarily, probes CPUID support, sets CR4 features when available, enables NX if extended CPUID reports it, installs the initial CR3 and paging bit, shifts the stack into virtual space, captures CPU family/model/vendor data into `new_cpu_data`, reloads the real kernel GDT and segments, zeroes stale `%gs`, clears the LDT, and calls through `initial_code` to `i386_start_kernel`. Temporary fault handling vectors use `early_fixup_exception` on a hand-built `pt_regs` frame until the real IDT is ready.

## Dependencies
Depends on page-table constants, bootparam layout, descriptor definitions, per-CPU segment selectors, and C helpers such as `mk_early_pgtbl_32()`, `early_fixup_exception`, `_printk`, and `dump_stack`. It is tightly paired with `head32.c` for page-table construction and C boot handoff.

## Integration Points
This is the raw architecture bootstrap that gets the machine from the loader's 32-bit state into a minimally sane paged kernel environment. Its static tables are later reused by higher-level MM setup, and its early handler array is installed by the C/IDT code before normal exception vectors exist.

## Risks
Everything here runs before normal debugging, locking, or memory allocators exist, so tiny mistakes in CR0/CR3/CR4 sequencing or page-table layout can hard-hang the machine. The early exception code is also intentionally minimal and recursion-prone, so unexpected faults usually degrade into halt loops.

## Test/Build Signals
Build signals are successful assembly for PAE and non-PAE variants with the expected early tables exported. Runtime signals are the ability to switch on paging, survive early exceptions long enough to reach C, and populate `new_cpu_data` without boot-time triple faults.
