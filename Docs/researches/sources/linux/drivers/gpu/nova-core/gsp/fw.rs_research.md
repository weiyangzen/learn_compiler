# Research: sources/linux/drivers/gpu/nova-core/gsp/fw.rs

## Purpose
This file wraps generated GSP firmware protocol bindings and provides the typed structures needed for queue messages, WPR metadata, LIBOS arguments, sequencer payloads, heap sizing, and shared-memory pointer helpers.

## Important APIs and Data Structures
`gsp_mem` provides DMA-safe pointer accessors for CPU/GSP queues. `LibosParams` computes WPR heap sizing. `GspFwWprMeta` builds Booter/GSP WPR metadata from `GspFirmware` and `FbLayout`. `MsgFunction` maps RPC/event function IDs. `SeqBufOpcode` and payload wrappers decode sequencer commands. `LibosMemoryRegionInitArgument`, `MsgqTxHeader`, `MsgqRxHeader`, `GspMsgElement`, `GspArgumentsCached`, `GspArgumentsPadded`, and `MessageQueueInitArguments` wrap generated protocol structs.

## Control Flow
Heap sizing chooses LIBOS2 for chipsets before GA102 and LIBOS3 for GA102+. `GspFwWprMeta::new()` fills firmware, bootloader, signature, heap, WPR, FRTS, VGA workspace, and framebuffer metadata for Booter. Message helpers initialize queue headers and RPC headers, calculate message lengths/page counts, expose function/sequence metadata, and set checksums. LIBOS argument initialization converts coherent DMA objects into ID8-named memory-region records.

## Dependencies
The file depends on generated `r570_144` bindings, the local `bitfield!` macro, coherent DMA, byte transmutation traits, alignment helpers, `FbLayout`, `GspFirmware`, `Cmdq`, chipset metadata, and numeric conversion helpers.

## Integration Points
`gsp.rs` uses log/RM argument wrappers, `gsp/cmdq.rs` uses queue headers and message elements, `gsp/commands.rs` uses `MsgFunction` and generated command structs, `gsp/boot.rs` builds `GspFwWprMeta`, and sequencer code uses opcode/payload wrappers.

## Risks
This file is tightly coupled to firmware version `r570_144`; protocol drift requires regenerating or updating wrappers. Many structs rely on explicit padding and safe `AsBytes`/`FromBytes` assumptions. Heap sizing clamps to firmware-defined ranges, so wrong constants can starve GSP-RM or waste VRAM. Queue pointer helpers use memory fences that are essential for CPU/GSP visibility.

## Test/Build Signals
Signals include successful compilation against generated bindings, correct WPR metadata consumed by Booter, command queue header layout accepted by GSP, init-done/static-info messages parsed correctly, and sequencer opcode decoding without `EINVAL` for firmware-provided commands.
