# Research: sources/linux/arch/arm/mach-rockchip/sleep.S

## Purpose
Contains the SRAM-copyable Rockchip resume stub used to restart execution after suspend.

## Important APIs/Data Structures
- `rockchip_slp_cpu_resume` is the actual resume entry copied from DDR to SRAM.
- Exported data words `rkpm_bootdata_l2ctlr_f`, `rkpm_bootdata_l2ctlr`, `rkpm_bootdata_cpusp`, and `rkpm_bootdata_cpu_code` are filled by `pm.c`.
- `rk3288_bootram_sz` exposes the blob size for boot SRAM allocation/copy logic.

## Control Flow
On resume the stub switches to SVC mode with interrupts masked, checks the current CPU ID, and lets only CPU0 continue. CPU0 optionally restores `L2CTLR`, reloads the resume stack pointer, fetches the physical resume function address, and branches to it. Non-boot CPUs stay in a `wfe` loop.

## Dependencies
Depends on ARM assembler helpers and on `pm.c` populating the bootdata symbols with physical addresses valid during early resume.

## Integration Points
This blob is copied into PMU SRAM by `pm.c` and is the assembly partner for the `rk3288_config_bootdata()` setup path.

## Risks
Everything here runs before normal kernel virtual-memory assumptions are reestablished. Bad physical addresses or incorrect CPU filtering would deadlock resume.

## Test/Build Signals
Built only with Rockchip suspend support. Runtime validation is successful resume from suspend with CPU0 returning to `cpu_resume`.
