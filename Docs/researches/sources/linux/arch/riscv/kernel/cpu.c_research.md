# Research: sources/linux/arch/riscv/kernel/cpu.c

## Purpose
Maintains RISC-V CPU identity information, validates CPU firmware descriptions, exposes hart lookup helpers, and implements `/proc/cpuinfo` formatting for the architecture.

## Important APIs/Data Structures
- Firmware helpers: `riscv_of_processor_hartid()`, `riscv_early_of_processor_hartid()`, `riscv_of_parent_hartid()`.
- ID caching: `riscv_get_mvendorid()`, `riscv_get_marchid()`, `riscv_cached_mvendorid()`, `riscv_cached_marchid()`, `riscv_cached_mimpid()`.
- Hotplug init path: `riscv_cpuinfo_starting()` plus `riscv_cpuinfo_init()` with `arch_initcall`.
- `/proc/cpuinfo` machinery: `print_isa()`, `print_vendor_isa()`, `print_mmu()`, `cpuinfo_op`.
- Per-CPU storage: `DEFINE_PER_CPU(struct riscv_cpuinfo, riscv_cpuinfo)`.

## Control Flow
Early boot validates DT CPU nodes against required ISA base properties and fallback policy. At runtime, a CPU hotplug callback populates cached vendor/arch/impl IDs either from SBI, M-mode CSRs, or zeros in unsupported modes. If `CONFIG_PROC_FS` is enabled, the seq_file iterator walks online CPUs and prints hart IDs, lowest-common-denominator ISA, MMU mode, optional DT-compatible uarch strings, cached machine IDs, and per-hart ISA extensions.

## Dependencies
Depends on ACPI/OF CPU enumeration, SBI and CSR accessors, cpufeature extension bitmaps from `cpufeature.c`, hart/CPU mapping helpers, and seq_file/proc infrastructure.

## Integration Points
Consumes `hart_isa` and ISA extension tables produced by cpufeature code and exposes them to userspace through `/proc/cpuinfo`. It also supplies hart lookup helpers used during early CPU discovery.

## Risks
- The deprecated `riscv,isa` fallback path is policy-sensitive and can reject firmware depending on `riscv_isa_fallback`.
- CPU identity output mixes all-hart common ISA and per-hart ISA; readers may misinterpret the difference if tooling expects a single capability line.

## Test/Build Signals
- `arch_initcall(riscv_cpuinfo_init)` is the init registration signal.
- Runtime signals include `/proc/cpuinfo` formatting and warnings for invalid or incomplete firmware CPU nodes.
