# Research: sources/linux/arch/arm/mach-omap2/omap-smc.S

## Purpose
Implements the low-level ARM secure monitor call stubs used by OMAP C code to invoke ROM or firmware services and manipulate AuxCoreBoot state.

## Important APIs/Data Structures
- Entry points:
- `_omap_smc1`
- `omap_smc2`
- `omap_smc3`
- `omap_modify_auxcoreboot0`
- `omap_auxcoreboot_addr`
- `omap_read_auxcoreboot0`
- The routines use ARM registers and `smc #0` or `smc #1` calling conventions rather than C-visible structs.

## Control Flow
Each entry saves the caller-visible register set needed by the chosen convention, rearranges arguments into the monitor ABI expected by OMAP ROM/PPA services, issues the `smc` instruction, and restores registers before returning. `omap_modify_auxcoreboot0`, `omap_auxcoreboot_addr`, and `omap_read_auxcoreboot0` are thin wrappers around fixed monitor API numbers for SMP startup coordination.

## Dependencies
- ARMv7 secure extension support.
- Callers in `omap-secure.c`, `omap-smp.c`, `omap-hotplug.c`, and related PM code.
- Constant API values are hard-coded here or supplied by callers.

## Integration Points
- `_omap_smc1` underlies the C wrapper `omap_smc1()` when OP-TEE is not used.
- `omap_smc2` and `omap_smc3` are the transport layer for secure HAL and RX-51 PPA dispatchers.
- AuxCoreBoot helpers connect directly to SMP bring-up and CPU hotplug control flow.

## Risks
- Any register-save mistake or ABI mismatch is catastrophic and hard to debug.
- There is no validation here; all parameter correctness is delegated to callers.
- `smc #0` versus `smc #1` differences encode firmware expectations that must remain aligned with secure-world implementation.

## Test/Build Signals
- Link-time symbol resolution into C files is the main build signal.
- Runtime success is visible only indirectly through working secure services, SMP boot, and PM flows.
