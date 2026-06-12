# Research: sources/linux/arch/parisc/kernel/head.S

## Purpose
`head.S` is the PA-RISC kernel entry and early boot assembly. It clears BSS, preserves boot arguments, builds the initial page tables, switches to the correct processor mode, installs the interrupt vector address, and transfers control into virtual-address kernel execution for both boot and SMP secondary CPUs.

## Important APIs/data structures
- Entry symbols:
  - `boot_args`
  - `parisc_kernel_start`
  - `common_stext`
  - `smp_slave_stext`
- External symbols imported from C/asm:
  - `init_task`, `init_stack`
  - `fault_vector_20`, `fault_vector_11`
  - `swapper_pg_dir`, `pmd0`, `pg0`
  - `start_parisc`, `common_stext`, `smp_callin`
- Page-zero fields like `MEM_PDC_LO`, `MEM_PDC_HI`, and console/IODC fields are used directly before C services exist.

## Control flow
- `parisc_kernel_start` begins in physical mode:
  - clears `sr4`-`sr7`
  - zeros `.bss`
  - saves bootloader arguments into `boot_args`
  - on `CONFIG_PA20`, probes for 64-bit capability and prints a fatal IODC message if the CPU is too old
  - initializes the temporary page-table hierarchy in `swapper_pg_dir`/`pmd0`/`pg0`
  - sets `cr24` and `cr25` to the root page directory
  - seeds the initial task pointer (`cr30`) and stack pointer
- On 64-bit builds it also seeds `_mcount`’s function descriptor GP when function tracing is enabled.
- SMP boot sets the page-zero rendezvous address to `smp_slave_stext`; non-SMP clears it.
- `common_stext` performs common transition work:
  - for 64-bit, switches into wide mode and asks PDC to make wide mode the default trap mode
  - for 32-bit, purges BTLBs
  - clears user space registers and protection registers
  - loads GP, chooses the correct interrupt vector (`fault_vector_11` or `fault_vector_20`), installs IVA in `cr14`
  - prepares an `rfi` into virtual mode with `KERNEL_PSW`
- `smp_slave_stext` is the secondary CPU path. It sets SRs, optionally enables wide mode early, loads the idle task/stack chosen by the monarch CPU, points to `swapper_pg_dir`, sets the return target to `smp_callin`, and branches into `common_stext`.

## Dependencies
- PA-RISC control register and PSW macros from `asm/psw.h`, `asm/assembly.h`, `asm/asm-offsets.h`.
- Early page-table constants from `linux/pgtable.h`.
- Boot-time C entry `start_parisc` and SMP helper `smp_callin`.
- PDC firmware entry point stored in page zero.

## Integration points
- This file is the handoff between the bootloader and the C kernel.
- It prepares the environment required by later firmware wrappers in `firmware.c`, trap handlers, scheduler/task structures, and SMP bring-up code.
- Its `boot_args` storage is the bridge for passing firmware/bootloader arguments into later kernel initialization.

## Risks
- Any mistake here is catastrophic: wrong page-table contents, wrong PSW bits, or bad `rfi` queue setup prevents the kernel from reaching C code.
- The file contains separate PA1.1 vs PA2.0 and 32-bit vs 64-bit paths; regressions can affect only one boot mode and be hard to spot.
- Wide-mode setup depends on firmware behavior, including a noted PCX-W2 firmware bug workaround.
- Secondary CPU startup shares this code path; errors can deadlock SMP systems before logging is available.

## Test/build signals
- Signals are almost entirely boot-time: successful entry to `start_parisc`, correct CPU rejection on unsupported hardware, and successful SMP secondary CPU call-in.
- Conditional assembly on `CONFIG_64BIT`, `CONFIG_PA20`, `CONFIG_SMP`, `CONFIG_HOTPLUG_CPU`, and `CONFIG_FUNCTION_TRACER` means config coverage matters.
- The code includes explicit comments about platform-specific firmware quirks, which are strong indicators that real-hardware boot testing is important.
