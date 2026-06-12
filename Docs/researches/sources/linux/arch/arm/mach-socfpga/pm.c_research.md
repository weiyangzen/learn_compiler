# Research: sources/linux/arch/arm/mach-socfpga/pm.c

## Purpose
This file implements suspend-to-RAM for SoCFPGA by copying a DDR self-refresh routine into OCRAM and invoking it through `cpu_suspend()`. It is the C-side suspend policy and OCRAM relocation logic paired with the assembly routine in `self-refresh.S`.

## Important APIs/Data Structures
Key state is the function pointer `socfpga_sdram_self_refresh_in_ocram`. Important routines are `socfpga_setup_ocram_self_refresh()`, `socfpga_pm_suspend()`, `socfpga_pm_enter()`, and `socfpga_pm_init()`. The code also uses an OCRAM `gen_pool` from an `mmio-sram` device tree node.

## Control Flow
Initialization locates the OCRAM SRAM device, allocates executable OCRAM space sized by `socfpga_sdram_self_refresh_sz`, maps it executable, copies the assembly self-refresh routine with `fncpy()`, and installs `socfpga_pm_ops`. Suspend entry for `PM_SUSPEND_MEM` disables the outer cache, invokes `cpu_suspend()` with `socfpga_pm_suspend()`, and re-enables the outer cache on resume; the inner suspend function then runs the OCRAM-resident self-refresh code against `sdr_ctl_base_addr`.

## Dependencies
It depends on DT-provided `mmio-sram`, the generic allocator pool exposed by that device, executable remapping support, ARM suspend core, outer-cache helpers, and `sdr_ctl_base_addr` from `socfpga.c`. The assembly routine and its size symbol come from `self-refresh.S`.

## Integration Points
This file is selected with `CONFIG_SOCFPGA_SUSPEND` and is the main consumer of the self-refresh assembly helper. It also depends on `socfpga.c` having mapped the SDR controller and on OCRAM infrastructure being present in the device tree.

## Risks
Running suspend code from OCRAM is necessary because SDRAM is entering self-refresh, but it also makes allocation and copy failures fatal for suspend support. The code assumes OCRAM executable mapping works and that the copied function size symbol remains exact.

## Test/Build Signals
Build signals include successful linkage with ARM suspend, fncpy, and the assembly helper. Runtime validation is the log line announcing self-refresh suspend support and successful repeated `mem` suspend/resume cycles.
