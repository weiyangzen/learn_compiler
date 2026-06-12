# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/clk/base.c

## Purpose
This file implements the shared NVKM clock subdevice framework: performance-state discovery, C-state validation, reclocking policy, thermal/voltage coordination, and the generic `nvkm_clk` lifecycle. Chip-specific clock files provide `nvkm_clk_func` callbacks, while this file turns BIOS/static pstate data and runtime requests into ordered calls to `calc`, `prog`, and `tidy`.

## Important APIs/Data Structures
Key public entry points are `nvkm_clk_ctor`, `nvkm_clk_new_`, `nvkm_clk_read`, `nvkm_clk_ustate`, `nvkm_clk_astate`, `nvkm_clk_tstate`, `nvkm_clk_dstate`, and `nvkm_clk_pwrsrc`. The main structures are `nvkm_clk`, `nvkm_pstate`, `nvkm_cstate`, `nvkm_domain`, and the callback table `nvkm_clk_func`. BIOS data is parsed through perf, cstep, boost, and vpstate helpers; voltage IDs are mapped through `nvkm_volt`.

## Control Flow
Construction initializes lists, workqueue state, boost/base limits, config options, and either BIOS-derived pstates or static callback-provided pstates. Init snapshots boot clocks, calls any chip init callback, then requests an initial pstate. Runtime requests update user, automatic, thermal, or device lower-bound state and schedule `nvkm_pstate_work`. That worker chooses the target pstate, updates PCIe link and RAM clocks, raises fan/voltage, calls chip clock programming, then lowers voltage/fan.

## Dependencies
The file depends on BIOS tables (`boost`, `cstep`, `perf`, `vpstate`), framebuffer RAM callbacks, thermal fan control, voltage mapping/setting, PCIe link control, kernel workqueues, wait queues, atomics, and device config options.

## Integration Points
All chip-specific clock implementations integrate by passing `nvkm_clk_func` into `nvkm_clk_ctor` or `nvkm_clk_new_`. Devfreq and power-source notifications drive `nvkm_clk_ustate`/`nvkm_clk_pwrsrc`. RAM reclocking integrates through `fb->ram->func`.

## Risks
Reclocking is highly order-sensitive: bad voltage mapping, missing BIOS data, or incorrect domain flags can overclock, under-volt, or select invalid C-states. Static pstate lists are not freed by the destructor, so callback ownership must be correct. Errors during post-program voltage/fan lowering are logged but overwrite the main return path.

## Test/Build Signals
Build coverage requires the clock subdev and all callback users to compile. Runtime signals are debug logs for pstate tables, boot clock reads, and errors from voltage, fan, RAM, or chip `calc`/`prog` callbacks. Useful tests are suspend/resume, AC/DC mode switches, thermal limit updates, and forced `NvClkMode`/`NvBoost` options.
