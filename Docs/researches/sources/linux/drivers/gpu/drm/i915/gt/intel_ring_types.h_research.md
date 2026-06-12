# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_ring_types.h

## Purpose
`intel_ring_types.h` defines the `struct intel_ring` state shared by ring emission, pinning, submission, and retire paths. It also defines cacheline constants used by ring-space calculations and hardware workarounds.

## Important APIs/data structures
- `CACHELINE_BYTES` is fixed at 64 bytes, even for older 32-byte-cacheline hardware, to keep ring workaround logic conservative.
- `CACHELINE_DWORDS` derives the dword count for command-space calculations.
- `struct intel_ring` contains lifetime (`kref`), backing storage (`i915_vma`, `vaddr`), pinning (`atomic_t pin_count`), ring positions (`head`, `tail`, `emit`), and size/space fields (`space`, `size`, `wrap`, `effective_size`).

## Control flow
This header does not implement control flow. Its fields are mutated by ring allocation/pin code, request emission, retire tracking, and submission callbacks. `head` loosely follows hardware `RING_HEAD`, `tail` is programmed into `RING_TAIL`, and `emit` advances while constructing a request.

## Dependencies
It includes Linux atomic, kref, and type definitions, and forward declares `struct i915_vma`. Users are expected to include `intel_ring.h` for helper functions and invariants.

## Integration points
The structure is embedded by reference in `i915_request`, `intel_context`, and `intel_engine_cs` legacy state. The comments explicitly note that the same type supports both global legacy engine rings and context-private execlists rings, which explains the atomic pin counter.

## Risks
The fields are low-level synchronization and hardware programming state. Incorrect `head`, `tail`, `emit`, `size`, or `wrap` values can lead to invalid offsets, incorrect space calculation, or a GPU hang. The type itself does not enforce locking; callers must follow the serialization described in surrounding code.

## Test/build signals
There are no direct tests in this header. Build and runtime coverage come through ring allocation/submission code and any selftests that construct or validate rings.
