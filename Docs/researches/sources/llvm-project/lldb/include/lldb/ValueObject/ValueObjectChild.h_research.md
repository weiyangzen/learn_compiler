# Research: sources/llvm-project/lldb/include/lldb/ValueObject/ValueObjectChild.h

## Purpose
Declares the `ValueObject` subclass representing a child/member/base/dereference view of another value.

## Important APIs/Data Structures
`ValueObjectChild` stores compiler type, type name, byte size, byte offset, bitfield size/offset, base-class flag, dereference flag, and optional invalid-context update capability.

## Control Flow
Parent `ValueObject` creation paths construct children with layout metadata. Child APIs report offsets, bitfields, type names, scope, base/deref status, and update by reading data from the parent.

## Dependencies
Depends on `ValueObject`, `CompilerType`, `ConstString`, LLDB definitions/enums/private enums/types, and optional.

## Integration Points
Core child representation for structs/classes, base classes, references, pointers, and synthetic child providers that need ordinary child behavior.

## Risks
Byte offset is signed while size is unsigned, and bitfield sizes are narrowed to `uint8_t`; callers must validate layout inputs. Friend classes indicate tight coupling with const-result and vtable creation.

## Test/Build Signals
Tests should cover base class children, dereference children, bitfields, invalid execution contexts, type-name display, and offset calculations.
