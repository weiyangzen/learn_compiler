# Research: sources/linux/arch/mips/include/asm/smp-cps.h

## Purpose
This header defines the boot-time data structures and entry points for MIPS CPS-style SMP support, where clusters, cores, and VPEs are brought up through a coordinated boot configuration.

## Important APIs/Data Structures
The key types are `struct vpe_boot_config`, `struct core_boot_config`, and `struct cluster_boot_config`, which together describe per-VPE entry state, per-core VPE masks/config arrays, and per-cluster power/cpumask/core arrays. The file also declares `mips_cps_cluster_bootcfg`, boot/init routines (`mips_cps_core_boot`, `mips_cps_core_init`, `mips_cps_boot_vpes`), power-management save/restore helpers, and exported exception entry symbols. `CPS_ENTRY_PATCH_INSNS` defines the patch footprint expected by low-level entry code.

## Control Flow
The data structures reflect the staged boot flow: cluster state points to cores, core state points to VPE boot descriptors, and helper routines bring cores online and then boot selected VPEs. Compile-time control flow is also significant: under `CONFIG_MIPS_CPS`, `mips_cps_smp_in_use()` is an external runtime query; otherwise it compiles to a constant-false inline stub.

## Dependencies
The header depends on atomic and cpumask types supplied by surrounding kernel headers and on CPS-specific low-level code providing the declared routines and exception labels. The assembler section additionally expects an external `mips_cps_bootcfg` symbol.

## Integration Points
Architecture SMP bring-up, suspend/resume paths, and exception-entry patching integrate through this header. Generic MIPS SMP code can query `mips_cps_smp_in_use()`, while CPS platform code consumes the boot configuration structures to coordinate power and startup sequencing.

## Risks
The boot structures are consumed by very low-level code, so any field-layout change has broad consequences. The header mixes C and assembly consumers, which raises the cost of incompatibility. The exception symbol declarations also imply that CPS startup depends on exact coupling with entry code elsewhere.

## Test/Build Signals
Build signal: successful compilation for both `CONFIG_MIPS_CPS` and non-CPS builds, including correct resolution of exception symbols and boot helpers. Runtime signals are successful secondary core/VPE bring-up and stable suspend/resume behavior on CPS-capable hardware.
