# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_ih.h

## Purpose
`amdgpu_ih.h` defines the common AMDGPU Interrupt Handler ring structures, timestamp helpers, callback interface, and public IH helper prototypes.

## Important APIs/Data Structures
- `AMDGPU_IH_MAX_NUM_IVS`, `IH_RING_SIZE`, and `IH_SW_RING_SIZE` define interrupt processing and buffer sizes.
- `struct amdgpu_ih_regs` stores register offsets for IH ring base/control/pointers/doorbells.
- `struct amdgpu_ih_ring` stores ring memory, GPU addresses, WPTR/RPTR shadows, enabled state, register layout, checkpoint wait queue, processed timestamp, and overflow state.
- Timestamp macros compare 48-bit timestamps with wraparound.
- `struct amdgpu_ih_funcs` provides ASIC callbacks for reading WPTR, decoding IVs, decoding timestamps, and writing RPTR.

## Control Flow
The header routes common interrupt processing through callback macros such as `amdgpu_ih_get_wptr`, `amdgpu_ih_decode_iv_ts`, and `amdgpu_ih_set_rptr`. Public functions initialize rings, write software IVs, wait for checkpoint processing, process interrupts, decode IVs, and name rings.

## Dependencies
It forward-declares AMDGPU device and IV entry types and relies on kernel wait queues, BOs, integer types, and callback definitions from includers.

## Integration Points
IH rings connect hardware interrupt delivery to `amdgpu_irq_dispatch`, GMC retry-fault timestamp filtering, software delegated interrupt rings, and reset/shutdown handling. ASIC interrupt source files implement the function table declared here.

## Risks
The macro `amdgpu_ih_decode_iv` references an `ih` identifier and is sensitive to caller context; most code should use explicit helpers/callbacks carefully. Timestamp comparisons assume 48-bit values. The ring structure contains both bus-address and BO-backed allocation modes, so init/fini must match the mode.

## Test/Build Signals
Build signals include callback signatures matching ASIC IH implementations. Runtime signals include stable interrupt processing, correct timestamp wrap comparisons, checkpoint wait behavior, and ring names reported for primary, software, IH1, and IH2 rings.
