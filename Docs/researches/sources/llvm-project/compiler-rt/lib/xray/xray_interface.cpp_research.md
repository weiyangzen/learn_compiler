# Research: sources/llvm-project/compiler-rt/lib/xray/xray_interface.cpp

## Purpose

`xray_interface.cpp` implements the C-facing XRay runtime API for handler installation, event type registration, object/function patching, function address lookup, and id packing.

## Important APIs and Data Structures

Global atomics hold installed handlers for normal, arg1, custom, and typed events plus the patching latch. `MProtectHelper` temporarily makes executable pages writable. Helper functions locate function sled ranges, patch individual sleds, patch whole objects, and coordinate page protection. Public APIs include `__xray_set_handler*`, `__xray_patch*`, `__xray_unpatch*`, `__xray_function_address*`, `__xray_max_function_id*`, `__xray_num_objects()`, and id pack/unpack helpers.

## Control Flow

Patching first checks initialization and atomically claims `XRayPatching`. Whole-object patching computes the page span covering all sleds, makes it writable/executable, then calls architecture-specific patch functions for each sled. Function patching computes the sled range for one function, protects that range, and patches only those sleds. Handler setters publish function pointers with release stores.

## Dependencies

It depends on sanitizer atomics, address hash map, memory protection APIs, XRay internal sled maps, global flags, and the architecture-specific patch functions declared in `xray_interface_internal.h`.

## Integration Points

`xray_init.cpp` populates `XRayInstrMaps`. Architecture files implement the sled rewriting functions. Log modes install handlers through these APIs. Public XRay clients call the exported patch/query functions.

## Risks

Failure paths inside `patchFunction()` can return before clearing `XRayPatching`, unlike some guarded paths. Page-size override must be a power of two. Function id lookup depends on function-index sections or ordered sled maps. DSO unloaded state must be respected.

## Test and Build Signals

Signals include patch/unpatch API tests, per-object and per-function patching tests, handler installation tests, typed-event registration tests, invalid id tests, page-protection failure handling, and architecture-specific sled byte checks.
