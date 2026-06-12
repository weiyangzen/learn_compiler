# Research: sources/gcc/libgo/runtime/go-construct-map.c

## Purpose
This helper constructs a Go map from a packed initializer blob emitted by the compiler.

## Important APIs/Data Structures
The main API is `__go_construct_map`, which receives a `maptype`, entry count, total entry size, value offset, and a pointer to serialized entries. It calls runtime functions `makemap`, `mapassign`, and `typedmemmove` to build the final map.

## Control Flow
The function allocates the target map with the entry count as a hint, then iterates linearly over the serialized key/value entries. For each element it uses the front of the blob as the key for `mapassign`, copies the value bytes from `entries + val_offset` into the destination slot, and advances by `entry_size`.

## Dependencies
It depends on runtime type metadata, compiler-emitted initializer layout, and the runtime map helpers matching that layout exactly.

## Integration Points
This sits at the compiler/runtime boundary: the compiler can emit a compact static representation of a map literal, and this helper turns it into a live runtime hash map during initialization.

## Risks
The code trusts the serialized layout completely, so any disagreement over key placement, value offset, or element type metadata will corrupt the constructed map. It also does no validation of duplicate keys; later inserts simply follow normal `mapassign` semantics.

## Test/Build Signals
Validation is mostly indirect: successful libgo/runtime build for supported targets plus runtime tests that exercise the exported symbol or startup path.
