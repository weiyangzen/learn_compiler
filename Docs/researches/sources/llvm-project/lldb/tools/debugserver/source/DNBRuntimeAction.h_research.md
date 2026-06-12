# Research: sources/llvm-project/lldb/tools/debugserver/source/DNBRuntimeAction.h

## Purpose
`DNBRuntimeAction.h` declares an abstract interface for runtime-specific callbacks tied to process startup, process state changes, and shared-library updates.

## Important APIs and Data Structures
- `DNBRuntimeAction` defines pure virtual methods:
  - `Initialize(nub_process_t pid)`
  - `ProcessStateChanged(nub_state_t state)`
  - `SharedLibraryStateChanged(DNBExecutableImageInfo *image_infos, nub_size_t num_image_infos)`
- The interface uses debugserver process, state, size, and image-info types.

## Control Flow
There is no implementation in this header. Concrete runtime action classes are expected to implement initialization, react to process state transitions, and handle shared-library state changes when image info arrays are supplied.

## Dependencies
The file does not include `DNBDefs.h`, but it uses `nub_process_t`, `nub_state_t`, `DNBExecutableImageInfo`, and `nub_size_t`. It therefore depends on those declarations being visible before inclusion.

## Integration Points
This is intended as an extension point for runtime behavior layered on top of process control. The shared-library callback shape matches debugserver image-info flows exposed elsewhere through callback types.

## Risks
- The methods are private by default because `class` has no `public:` section. That makes direct use as a normal public polymorphic interface awkward unless friendship or derived-class-only use is intended.
- There is no virtual destructor, which is risky if objects are deleted through `DNBRuntimeAction *`.
- Missing includes make the header order-dependent.

## Test and Build Signals
Build signals should include standalone inclusion tests to catch missing type declarations and access-level surprises. API tests should verify that intended concrete runtime action types can override and be invoked through the chosen ownership model.
