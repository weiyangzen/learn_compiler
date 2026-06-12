# Research: sources/linux/drivers/gpu/drm/panthor/panthor_regs.h

## Purpose

`panthor_regs.h` centralizes Panthor GPU, MMU, job, CSF, MCU, and PWR_CONTROL register offsets and bitfield helpers. It is a hardware contract header consumed by Panthor subsystems that program or decode GPU registers.

## Important APIs/Data Structures

The file contains macros rather than C data structures. Major groups include:

- GPU identity/features/status: `GPU_ID`, `GPU_L2_FEATURES`, `GPU_MEM_FEATURES`, `GPU_MMU_FEATURES`, `GPU_AS_PRESENT`, `GPU_STATUS`, `GPU_FEATURES`, presence/ready/power registers.
- GPU interrupts and commands: `GPU_INT_*`, `GPU_IRQ_*`, `GPU_CMD`, `GPU_SOFT_RESET`, `GPU_HARD_RESET`, cache flush command macros.
- MMU registers: `MMU_INT_*`, `MMU_BASE`, `MMU_AS()`, `AS_TRANSTAB()`, `AS_MEMATTR()`, `AS_LOCKADDR()`, `AS_COMMAND()`, `AS_FAULTSTATUS()`, `AS_FAULTADDRESS()`, and `AS_TRANSCFG()` bitfields.
- CSF/job registers: `JOB_INT_*`, `CSF_GPU_LATEST_FLUSH_ID`, `CSF_DOORBELL()`, and `CSF_GLB_DOORBELL_ID`.
- MCU registers: `MCU_CONTROL`, `MCU_STATUS`, and status/command values.
- PWR_CONTROL registers and bitfields: `PWR_INT_*`, `PWR_STATUS`, `PWR_COMMAND`, command/domain/subdomain helpers, and domain present/ready/transition registers.

## Control Flow

There is no runtime control flow. Other files compose these macros into register reads/writes. For example, `panthor_mmu.c` uses `AS_*` and `MMU_INT_*` for address-space programming and fault decode; `panthor_sched.c` uses job interrupt and doorbell macros; `panthor_pwr.c` uses `PWR_*` registers for power transitions; GPU reset/cache code uses `GPU_CMD` and cache command fields.

## Dependencies

The macros assume Linux bit helpers such as `BIT()`, `BIT_U64()`, `GENMASK()`, and `GENMASK_ULL()` are available from including contexts. The file is derived from Mali register maps and is tied to Panthor/Mali CSF hardware semantics.

## Integration Points

This header is the shared hardware vocabulary across Panthor MMU, scheduler, firmware, GPU, power, IRQ, and hardware probing code. It also defines helper extraction macros such as `GPU_MMU_FEATURES_VA_BITS()` and `GPU_MMU_FEATURES_PA_BITS()` that feed VM page-table configuration.

## Risks

Register headers carry high blast radius: a wrong offset or bitfield shifts multiple subsystems. Specific risks include 32-bit versus 64-bit register access mismatches, command bitfield overlap, stale definitions for new GPU revisions, and macros that assume field ranges without masking caller input. PWR domain definitions are especially coupled to sequencing rules in `panthor_pwr.c`.

## Test/Build Signals

Build signals are broad Panthor compile coverage and sparse/static analysis for shift widths. Runtime validation comes from successful GPU feature probing, MMU AS activation, job IRQ/doorbell delivery, cache flush completion, soft reset, and PWR domain transitions on hardware or emulation.
