# Research: sources/llvm-project/lldb/include/lldb/ValueObject/ValueObjectVTable.h

## Purpose
Declares a `ValueObject` that presents a C++ object's virtual function table and its function pointer entries.

## Important APIs/Data Structures
`ValueObjectVTable` stores a `Symbol *` for the vtable, cached number of entries, and cached address size. It overrides type/name/display, byte size, child count, scope, and update behavior.

## Control Flow
`Create` builds a vtable view for a parent object. `UpdateValue` locates the vtable pointer/symbol and caches entry metadata. Child creation exposes each virtual function pointer as a child value.

## Dependencies
Depends on `ValueObject.h` and indirectly on symbol, compiler type, process memory, and address support.

## Integration Points
Used by `ValueObject::GetVTable` and C++ debugging features that inspect dynamic dispatch data.

## Risks
Only valid for C++ class objects with vtables. ABI differences, stripped symbols, unreadable memory, or stale process state can produce errors or zero children. Cached address size must match process target.

## Test/Build Signals
Tests should cover classes with/without vtables, multiple targets/address sizes, unreadable vtable memory, symbol name display, and child pointer values.
