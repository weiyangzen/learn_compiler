# Research: sources/llvm-project/flang/include/flang/Runtime/temporary-stack.h

## Purpose
Declares runtime stack-like containers for dynamically resizable temporary values or descriptors used by HLFIR lowering.

## Important APIs/Data Structures
- Value stack APIs: `CreateValueStack`, `PushValue`, `PopValue`, `ValueAt`, and `DestroyValueStack`.
- Descriptor stack APIs: `CreateDescriptorStack`, `PushDescriptor`, `PopDescriptor`, `DescriptorAt`, and `DestroyDescriptorStack`.
- Opaque `void *` identifies the stack implementation.
- `Descriptor` values are copied into caller-provided descriptor storage on pop/lookup.

## Control Flow
Lowering creates a stack, pushes descriptors or descriptor-plus-value copies, later pops or indexes entries into suitably sized result descriptors, and destroys the stack at lifetime end. Value-stack popped descriptors point to dynamically allocated copies that the caller must free.

## Dependencies
Includes `entry-names.h` and `<stdint.h>`.

## Integration Points
Used by HLFIR lowering for temporaries whose count is dynamic. It interacts with descriptor sizing rules and allocation ownership for copied values.

## Risks
The two opaque stack flavors are incompatible. Callers must destroy stacks and must not use them afterward. `retValue` descriptors must be large enough for rank/addendum. Value-stack ownership is subtle because popped values are dynamic copies requiring caller cleanup.

## Test/Build Signals
Tests should cover push/pop order, indexed access without ownership transfer, descriptor sizes with ranks/addenda, destruction, value-copy lifetime/freeing, and misuse prevention between value and descriptor stack handles.
