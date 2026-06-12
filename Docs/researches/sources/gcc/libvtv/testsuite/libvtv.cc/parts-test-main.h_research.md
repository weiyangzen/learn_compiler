# Research: sources/gcc/libvtv/testsuite/libvtv.cc/parts-test-main.h

## Purpose
This header declares `MainParts`, the small polymorphic-container wrapper used by the parts-test runtime case.

## Important APIs/Data Structures
- The important data structure is `std::vector<ExtraParts*> main_extra_parts_`.
- The public virtual API is `AddParts`, `PreEarlyInitialization`, and the destructor.

## Control Flow
No control flow lives in the header, but it establishes that the container class itself is polymorphic and owns a sequence of base pointers.

## Dependencies
It depends on `<vector>` and the forward declaration of `ExtraParts`.

## Integration Points
Included by `parts-test-main.cpp`, it provides the ownership and dispatch shape that the runtime test exercises.

## Risks
- The file intentionally forward-declares `ExtraParts`, so any ownership or deletion details are only visible in the implementation file.

## Test/Build Signals
The file has no standalone driver. Its practical signal is successful compilation and linkage as a helper translation unit or header in the companion testcase.
