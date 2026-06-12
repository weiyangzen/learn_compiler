# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_gpu_commands.h

## Purpose
`intel_gpu_commands.h` centralizes command header encodings, opcode constants, bit fields, helper macros, and small address helpers used when i915 builds GPU command streams.

## Important APIs/data structures
The file defines command alignment constants, instruction client/subclient fields, `MI_INSTR()`, `GFX_INSTR()`, `MEDIA_INSTR()`, and `GSC_INSTR()`. It provides MI commands such as `MI_NOOP`, `MI_USER_INTERRUPT`, `MI_BATCH_BUFFER_START`, `MI_FLUSH_DW`, register load/store commands, semaphore commands, `MI_UPDATE_GTT`, and `MI_MATH` helpers. It also defines blitter commands, PIPE_CONTROL flags, media commands, GSC firmware/HECI packet commands, `gen8_canonical_addr()`, `gen8_noncanonical_addr()`, and `__gen6_emit_bb_start()`.

## Control flow
There is almost no runtime control flow. Consumers use macros to emit DWORD command headers and flags into ring buffers or batch buffers. The inline address helpers canonicalize or mask 48-bit graphics addresses, and `__gen6_emit_bb_start()` appends a two-DWORD batch-buffer-start sequence to a command pointer.

## Dependencies
The header depends on Linux bit operations and register field macros available through the included environment. It is included by engine command emission, GGTT bind command generation, command parser tables, media/GSC paths, and blitter helpers.

## Integration points
The macros are part of the contract between high-level i915 request construction and hardware command streamer formats. `MI_UPDATE_GTT` is used by GPU-assisted GGTT binding. PIPE_CONTROL flags integrate with flush/invalidate emission. GSC opcodes support GSC firmware and HECI command packets.

## Risks
Opcode and bitfield constants are hardware ABI. A wrong length field, client id, address-space bit, or cache flush flag can produce invalid batches, hangs, security issues, or silent memory corruption. Some names are platform-overloaded, such as bit 22 meaning GGTT/PPGTT in many MI commands.

## Test/build signals
Build signals are broad because many files include this header. Runtime validation comes from successful request emission, command parser acceptance, GPU batch execution, GGTT bind commands, blitter operations, PIPE_CONTROL flush behavior, and GSC command paths.
