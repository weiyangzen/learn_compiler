# Research: sources/linux/drivers/media/platform/qcom/camss/camss-vfe-17x.c

## Purpose
This file implements VFE v170 hardware operations for CAMSS. It supports RDI-focused streaming through VFE bus write masters, interrupt handling, buffer completion, register updates, global reset, and integration with the common VFE v2 output helpers.

## Important APIs/Data Structures
The exported operation table is `vfe_ops_170`. It supplies `global_reset`, `hw_version`, ISR hooks, PM-domain hooks, reg-update hooks, subdev init, enable/disable, halt, violation read, and write-master start/stop/update callbacks. `vfe_isr_ops_170` maps common ISR events to v170 handlers, and `vfe_video_ops_170` connects queue/flush operations to `vfe_queue_buffer_v2()` and `vfe_flush_buffers()`.

## Control Flow
`vfe_global_reset()` masks reset ack and writes reset bits for core, CAMIF, bus, bridge, registers, testgen, DSP, idle CGC, and RDI blocks. `vfe_enable()` enables common IRQs once per stream group, reserves one write master for the line, then calls `vfe_enable_output_v2()`. Write-master start configures bus debug/status, address sync, CGC override, burst, default width/stride, no drop/subsample behavior, and MIPI RAW mode. The ISR reads top and bus IRQ status, clears both, dispatches reset ack, RDI reg-update, SOF, composite done, and WM done events. WM done rotates buffers, updates the next address, decrements active count when no pending buffer exists, and completes the ready vb2 buffer.

## Dependencies
The file depends on Linux interrupt/MMIO/iopoll APIs and common CAMSS/VFE helpers from `camss.h` and `camss-vfe.h`, including `vfe_reserve_wm()`, `vfe_release_wm()`, `vfe_enable_output_v2()`, `vfe_put_output()`, `vfe_buf_get_pending()`, `vfe_isr_reset_ack()`, `vfe_isr_comp_done()`, and PM-domain helpers.

## Integration Points
The common VFE core selects `vfe_ops_170` from SoC resources and calls `vfe_subdev_init()` to install ISR and video ops. The file expects common output state in `struct vfe_line`, `struct vfe_output`, and `wm_output_map` to be initialized by the VFE core.

## Risks
The ISR checks `status0 & BIT(9)` before inspecting bus WM done bits, which is a hardware-specific gate and could miss completion events if mask semantics differ. `vfe_get_output()` reserves exactly one WM per line, so multi-plane capture is not handled here. There is a likely typo-level risk in the SOF loop using `status0` with `STATUS_1_RDI_SOF()` bits, so regression tests should watch SOF behavior. Halt is a no-op that relies on output disable paths.

## Test/Build Signals
Signals include successful reset ack completion, register-update completion for each RDI line, buffer timestamps/sequences advancing, no missing-ready-buffer logs, and no VFE violation logs. Build coverage validates the `vfe_hw_ops` and ISR ops table shape against `camss-vfe.h`.
