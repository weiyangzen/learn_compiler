# Research: sources/linux/drivers/gpu/nova-core/gsp/boot.rs

## Purpose
This file orchestrates the full GSP boot sequence: VBIOS parsing, GSP firmware loading, framebuffer layout, FWSEC-FRTS execution, SEC2 Booter execution, sequencer run, GSP initialization wait, and basic GPU info query.

## Important APIs and Data Structures
The main API is `Gsp::boot()`. Helper `run_fwsec_frts()` creates WPR2 through FWSEC. It uses `GspFirmware`, `FbLayout`, `FwsecFirmware`, `FwsecFirmwareWithBl`, `BooterFirmware`, `GspFwWprMeta`, `Cmdq`, command wrappers, and GSP/SEC2 Falcon handles.

## Control Flow
Boot creates a VBIOS object, loads GSP firmware, computes framebuffer layout, runs FWSEC-FRTS and validates WPR2 registers, builds SEC2 Booter firmware and WPR metadata, queues early `SetSystemInfo` and `SetRegistry` commands, resets and boots the GSP Falcon with LIBOS argument DMA address, runs SEC2 Booter with WPR metadata address, writes GSP bootloader app version, waits for RISC-V active, runs the GSP sequencer, waits for init-done, and fetches/display GPU static info.

## Dependencies
The file depends on VBIOS support, Falcon engines, framebuffer layout, firmware loaders, GSP command queue/protocol wrappers, generated registers, polling/timeouts, and the sequencer module referenced by this boot path.

## Integration Points
`Gpu::new()` calls this after creating Falcon and GSP runtime objects. It is the central integration point for nearly every Nova Core subsystem in this work item.

## Risks
Ordering is critical: WPR2 must not already exist, FWSEC must run before Booter, commands are queued before the GSP consumes the queue, Booter mailbox status must be checked, and RISC-V active polling must complete before sequencer execution. Many failures surface as hardware timeouts or mailbox status codes with limited recovery.

## Test/Build Signals
Signals include WPR2 register bounds matching `FbLayout`, zero FRTS scratch error, zero Booter mailbox status, RISC-V active within five seconds, sequencer completion, GSP init-done event, and successful GPU name logging.
