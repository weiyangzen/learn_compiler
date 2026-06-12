# Research: sources/linux/drivers/gpu/drm/msm/adreno/a6xx_gmu.c

## Purpose

This file implements the Adreno A6xx-family GMU control plane. It boots and stops GMU firmware, manages HFI startup, RPMh/PDC low-power sequencing, GPU/GX power-domain handshakes, GMU-owned frequency and bandwidth voting, GMU memory objects, ACD setup, runtime PM support, IRQ recovery, and probe/remove wiring for both full GMU and GMU-wrapper/RGMU platforms.

## Important APIs/Data Structures

- `a6xx_gmu_resume()` and `a6xx_gmu_stop()` are the main runtime entry points used by the GPU PM callbacks.
- `a6xx_gmu_init()`, `a6xx_gmu_wrapper_init()`, and `a6xx_gmu_remove()` own probe-time setup and teardown of clocks, MMIO, power domains, IRQs, HFI buffers, GMU virtual memory, and RPMh state.
- `a6xx_gmu_set_freq()` updates the GMU's GPU performance index, bandwidth index, AB vote bits on A750-family targets, and either HFI DCVS or legacy OOB DCVS programming.
- `a6xx_gmu_set_oob()` and `a6xx_gmu_clear_oob()` implement direct CPU-to-GMU out-of-band handshakes for boot/slumber, GPU register access, DCVS, and perf-counter retention.
- `struct a6xx_gmu_bo` buffers (`hfi`, `debug`, `icache`, `dcache`, `dummy`, `log`) are allocated through `msm_gem` and pinned in the GMU VM.
- RPMh vote tables are built into `gx_arc_votes`, `dep_arc_votes`, `cx_arc_votes`, `gpu_ib_votes`, and the HFI `acd_table`.

## Control Flow

- GMU initialization starts from `a6xx_gmu_init()`: configure DMA, enable PM, gather clocks, create a private GMU VM, allocate fixed and dynamic GMU BOs, map GMU and RSCC registers, request `hfi` and `gmu` IRQs, attach CX/GX power domains, load QMP, build OPP/RPMh vote tables, probe ACD, initialize HFI queues, and program RPMh/PDC sequencing.
- Wrapper initialization is smaller: `a6xx_gmu_wrapper_init()` configures the compatible device, clocks, MMIO offset, CX/GX domains, completion/notifier state, and marks the GMU as legacy/manual without allocating full GMU firmware memory or IRQ resources.
- Runtime resume runs `a6xx_gmu_resume()` under `gmu->lock`: resume GMU and GX domains, set GMU clock rates, enable clocks, perform secure SCM/fuse initialization, read A8xx slice info, set initial bandwidth, enable GMU IRQ, select cold/warm boot, start GMU firmware, start HFI, enable HFI fault IRQ, and set the requested GPU frequency.
- Firmware start (`a6xx_gmu_fw_start()`) handles RPMh wake, cold-boot firmware loading, HFI queue table programming, fence range setup, chip-id/log pointer programming, CX GBIF programming, power configuration, CM3 startup, legacy GX rail/SPTPRAC bring-up, and HFI queue activation.
- Runtime stop (`a6xx_gmu_stop()`) chooses graceful slumber via `a6xx_gmu_shutdown()` unless the GMU is hung. Graceful shutdown waits for idle, halts the bus, sends prepare-slumber or legacy BOOT_SLUMBER OOB, stops HFI/IRQs, and asks RPMh to power off. Failure falls back to `a6xx_gmu_force_off()`.
- IRQs report GMU watchdog, AHB bus, fence, and CM3 firmware faults. Watchdog/firmware faults mark `gmu->hung`, delete the hangcheck timer, and queue GPU recovery.

## Dependencies

- GPU-side types and helpers from `a6xx_gpu.h`, `adreno_gpu.h`, `msm_gem.h`, `msm_mmu.h`, and `msm_gpu_trace.h`.
- GMU/HFI register definitions from `a6xx_gmu.xml.h` and HFI functions declared in `a6xx_gmu.h`/`a6xx_hfi.h`.
- Linux PM, OPP, clock, IRQ, completion, firmware SCM, interconnect/cmd-db/TCS, platform resource, and generic PM-domain APIs.
- Qualcomm platform services: `qcom_scm_gpu_init_regs()`, `qmp_send()`, `cmd_db_read_aux_data()`, and AOSS/QMP handles.

## Integration Points

- `a6xx_gpu.c` calls this file for runtime PM, hardware init OOB protection, devfreq updates, sysprof IFPC blocking, reset/recovery, and destruction.
- `a6xx_hfi.c` consumes the initialized HFI queues and GMU vote tables for firmware messages.
- `a6xx_gpu_state.c` reads GMU register ranges and snapshots GMU BOs/history, so GMU memory lifetime and `gmu->initialized` checks are part of diagnostics.
- Device tree must provide the `qcom,gmu` node, GMU MMIO, optional `rscc`, `gmu_pdc`, `gmu_pdc_seq`, `cx_dbgc`, power domains, clocks, IRQ names, OPP tables, and optional QMP.
- Devfreq/OPP integration uses `a6xx_gmu_get_freq()` and `a6xx_gmu_set_freq()` to keep the Linux frequency view synchronized with GMU firmware state.

## Risks

- OOB handshakes require `gmu->lock`; missing the lock or clearing the wrong legacy/non-legacy bit can wedge boot, slumber, DCVS, or performance-counter retention.
- Firmware memory layout is generation-sensitive. Wrong fixed IOVAs or cache/dcache sizes can cause GMU firmware block-load failures or later page faults.
- RPMh/PDC setup is highly SoC-specific; incorrect sequencer words, offsets, or A7xx/A8xx special cases can prevent CX/GX collapse or wake.
- Error unwinds in probe cross GEM, VM, IRQ, power-domain, QMP, and MMIO resources. Partial initialization mistakes can leak references or leave IRQs registered.
- `a6xx_gmu_pwrlevels_probe()` return is not checked in `a6xx_gmu_init()`, so vote-table failures need careful review because later HFI frequency/bandwidth messages assume usable tables.
- Force-off recovery manipulates fences, bus halt, CM3 reset, GPU reset, and RPMh state; generation exceptions such as A610/A8xx reset behavior matter.

## Test/Build Signals

- Build signal: successful compilation requires GMU XML register names, HFI declarations, OPP/cmd-db/QMP APIs, and all generation predicates referenced here.
- Probe signal: kernel logs should show no GMU firmware load, IRQ request, OPP, ACD, QMP, or RPMh vote initialization errors.
- Runtime signal: resume should enable GMU/HFI IRQs, start firmware/HFI, and set the requested frequency; suspend should reach idle/slumber without `Unable to slumber GMU`, `power off the GPU RSC`, or fence errors.
- Recovery signal: GMU watchdog or CM3 fault should queue GPU recovery and complete a stop/resume cycle without leaving CX/GX domains stuck on.
- Devfreq signal: `trace_msm_gmu_freq_change()` should reflect performance-index transitions, and OPP bandwidth/AB votes should match the selected OPP on BCM-enabled targets.
