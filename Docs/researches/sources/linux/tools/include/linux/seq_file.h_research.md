# Research: sources/linux/tools/include/linux/seq_file.h

## Purpose

`seq_file.h` provides the smallest possible tools declaration for Linux `seq_file` consumers. It lets code mention `struct seq_file *` without importing the kernel virtual-file formatting implementation.

## Important APIs/Data Structures

The only data structure is an incomplete forward declaration: `struct seq_file;`. No fields or functions are exposed.

## Control Flow

There is no control flow. The header only affects type checking for pointers and prototypes.

## Dependencies

The header has no includes or external dependencies.

## Integration Points

It integrates with headers that declare callbacks or helpers taking `struct seq_file *` but whose tools build never dereferences or instantiates the structure.

## Risks

Because the type is incomplete, consumers cannot allocate it, access fields, or call missing `seq_printf()`-style APIs. Any such use requires a fuller tools implementation.

## Test/Build Signals

Compile success of pointer-only declarations is the expected signal. Errors about incomplete type size or missing seq helpers indicate the consumer has moved beyond this shim's scope.
