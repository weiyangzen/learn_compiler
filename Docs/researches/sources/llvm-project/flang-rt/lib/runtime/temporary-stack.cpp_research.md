# Research: sources/llvm-project/flang-rt/lib/runtime/temporary-stack.cpp

## Purpose

`temporary-stack.cpp` implements opaque runtime stacks for HLFIR temporaries. One stack owns deep-copied descriptor values, while another stores descriptor copies without copying the pointed-to data.

## Important APIs/Data Structures

- `DescriptorStorage<COPY_VALUES>` is a small vector-like container of `Descriptor *` entries with manual allocation.
- `ValueStack` aliases `DescriptorStorage<true>` and copies described values into newly allocated storage.
- `DescriptorStack` aliases `DescriptorStorage<false>` and copies only descriptors.
- Public APIs include `CreateValueStack`, `PushValue`, `PopValue`, `ValueAt`, `DestroyValueStack`, and matching descriptor-stack routines.
- `checkedMultiply` guards capacity arithmetic, and `cloneDescriptor` allocates descriptor-sized storage and placement-constructs a descriptor copy.

## Control Flow

Stack creation allocates a `DescriptorStorage` object with runtime allocation helpers and initializes capacity to eight elements.

`push` grows capacity by doubling when full, clones the source descriptor, stores it, and increments size. For `ValueStack`, it clears the clone base address, allocates storage for the clone, and calls `AssignTemporary` to copy the source value into owned storage.

`pop` validates that the stack is nonempty, removes the last descriptor, assigns it into the caller-provided output descriptor, and frees the descriptor allocation. `at` copies an indexed descriptor into the output descriptor without removing it.

Destruction walks all remaining entries, destroys owned value storage for `ValueStack`, frees descriptor allocations, and frees the pointer array.

## Dependencies

- `flang/Runtime/temporary-stack.h` declares the opaque runtime ABI.
- `Descriptor` provides descriptor sizing, allocation, assignment, destruction, and base-address updates.
- `flang/Runtime/assign.h` supplies `AssignTemporary` for value copying.
- Runtime memory and terminator helpers handle allocation and diagnostics.
- ISO Fortran binding wrappers define descriptor interoperability types.

## Integration Points

- HLFIR lowering can store temporaries through opaque `void *` handles without linking to STL containers.
- `ValueStack` supports value lifetime extension by owning copied data; `DescriptorStack` supports descriptor bookkeeping without duplicating data.
- The APIs rely on caller-provided output descriptors being large enough for the rank/addendum of the copied descriptor.

## Risks

- `DescriptorAt` calls `getValueStorage(opaquePtr)->at(...)` instead of `getDescriptorStorage(opaquePtr)->at(...)`; if intentional APIs pass a descriptor stack handle, this appears to address it as the wrong storage type.
- `pop` frees the descriptor object after assigning it to `out`; for value stacks this transfers the descriptor and owned allocation to the caller rather than destroying data immediately.
- Capacity growth uses 64-bit arithmetic but still crashes on overflow or allocation failure.
- The storage is not thread-safe and has no handle validation; passing a value-stack handle to descriptor-stack APIs or vice versa is unsafe.

## Test/Build Signals

- Tests should cover push/pop/at ordering, capacity growth beyond eight entries, value deep-copy semantics, descriptor shallow-copy semantics, and destruction of unpopped value entries.
- A targeted test should exercise `DescriptorAt` on a descriptor stack to confirm or expose the accessor mismatch.
- Error-path tests should isolate empty pop and out-of-bounds access crashes.
- Offload builds should compile the `RT_OFFLOAD_API_GROUP` portions.
