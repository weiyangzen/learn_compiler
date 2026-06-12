# Research: sources/linux/arch/mips/kernel/fpu-probe.c

## Purpose
This file probes MIPS floating-point hardware capabilities at boot and configures the kernel's view of FPU behavior. It decides whether the CPU has a real FPU, derives FCSR writable bits, detects IEEE 754-2008 NaN and ABS/NEG behavior, and sets fallback state for FPU emulation or `nofpu` booting.

## Important APIs/Data Structures
- `struct cpuinfo_mips *c` is the central state carrier; the file updates `fpu_id`, `fpu_csr31`, `fpu_msk31`, `options`, and `ases`.
- `cpu_get_fpu_id()` temporarily enables CP1, reads `CP1_REVISION`, then restores `CP0_STATUS`.
- `cpu_set_fpu_opts()` is the main hardware path and `cpu_set_nofpu_opts()` is the emulator path.
- Boot knobs are carried by the `ieee754` enum, `mips_fpu_disabled`, and `mips_nofpu_msk31`.

## Control Flow
- Early boot may parse `ieee754=` via `early_param`, updating the global IEEE mode and immediately reprogramming `boot_cpu_data`.
- Hardware probing starts with `cpu_get_fpu_id()`, then `cpu_set_fpu_fcsr_mask()` writes/reads FCSR variants to discover which bits are truly programmable.
- `cpu_set_fpu_2008()` checks ISA level and `MIPS_FPIR_HAS2008`, then determines supported NaN encodings and whether `ABS2008`/`NAN2008` behave as dynamic or fixed bits.
- If `nofpu` or no hardware FPU is used, `cpu_set_nofpu_2008()` and `cpu_set_nofpu_id()` synthesize emulator-visible FIR/FCSR behavior instead.

## Dependencies
- Uses low-level CP0/CP1 helpers from `<asm/mipsregs.h>` and `<asm/fpu.h>`.
- Relies on CPU feature flags and ISA macros from `<asm/cpu.h>`, `<asm/cpu-features.h>`, and `<asm/cpu-type.h>`.
- Updates globals such as `boot_cpu_data`, `mips_use_nan_legacy`, and `mips_use_nan_2008` defined elsewhere in MIPS CPU/FPU support.

## Integration Points
- Called by wider CPU feature discovery through `cpu_set_fpu_opts()` / `cpu_set_nofpu_opts()`.
- The `ieee754=` and `nofpu` boot parameters feed directly into ABI and emulator behavior.
- The resulting `cpuinfo_mips` fields drive ELF/FPU ABI decisions, exception handling, and the in-kernel FPU emulator's exposed feature set.

## Risks
- The code directly toggles CP1 availability and writes FCSR state, so ordering mistakes can corrupt early boot CPU state.
- NaN mode policy is ABI-visible; wrong detection can break user binaries that expect legacy or 2008 NaN conventions.
- The emulator path reuses boot-time masks captured from hardware, so a wrong baseline can skew all later software FP behavior.

## Test/Build Signals
- Build-time coverage depends on `CONFIG_MIPS_FP_SUPPORT`; the companion header provides stubs otherwise.
- Boot-time signals are `early_param("ieee754", ...)` and `__setup("nofpu", ...)`.
- Practical validation would come from booting with different `ieee754=` modes, verifying `/proc/cpuinfo`-style FPU reporting, and exercising FP exceptions or NaN-sensitive userspace.
