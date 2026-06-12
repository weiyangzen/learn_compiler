# Research: sources/linux/arch/um/kernel/um_arch.c

## Purpose
- Owns UML architecture setup, command-line parsing, CPU info reporting, memory layout sizing, and suspend hooks.

## Important APIs/Data Structures
- Notable file-scope state: `unsigned long uml_physmem;`, `unsigned long start_vm;`, `unsigned long end_vm;`, `static int have_root __initdata;`, `static int have_console __initdata;`.
- Relevant macros or build constants: `DEFAULT_COMMAND_LINE_ROOT`, `DEFAULT_COMMAND_LINE_CONSOLE`, `MIN_VMALLOC`.
- Exported symbols/hooks: `EXPORT_SYMBOL(boot_cpu_data);`, `EXPORT_SYMBOL(uml_physmem);`, `EXPORT_SYMBOL(physmem_size);`, `EXPORT_SYMBOL(task_size);`.

## Control Flow
- `linux_main()` computes top-of-address-space layout, parses boot arguments, seeds command line defaults, and then transfers into higher-level architecture setup.
- Later init paths expose `/proc/cpuinfo`, install panic and suspend notifiers, and provide no-op or copy-based text patching hooks that satisfy generic x86-like interfaces in UML form.

## Dependencies
- Direct includes reference: `<linux/cpu.h>`, `<linux/delay.h>`, `<linux/init.h>`, `<linux/mm.h>`, `<linux/ctype.h>`, `<linux/module.h>`, `<linux/panic_notifier.h>`, `<linux/seq_file.h>`, ....
- This file sits on the kernel-facing side of UML and depends on Linux core subsystems plus the host adapter APIs exposed through `os.h`/SKAS helpers.

## Integration Points
- The file is a glue layer in UML, so its value is mostly at subsystem boundaries rather than as a standalone algorithm.

## Risks
- Address-space synchronization bugs can leak stale mappings or turn host errors into guest memory corruption.

## Test/Build Signals
- The file is 551 lines long, so build coverage should at least compile this translation unit in a UML-enabled configuration.
