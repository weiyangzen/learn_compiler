# Research: sources/linux/arch/x86/kvm/tss.h

## Purpose
This header defines compact in-memory layouts for 32-bit and 16-bit x86 Task State Segments (TSS). In KVM's x86 code these layouts serve as structural definitions for code that needs to read, write, or emulate legacy task-state content without re-declaring the hardware-defined field ordering.

## Important APIs/Data Structures
- `struct tss_segment_32`: models the 32-bit TSS, including privilege stack pointers (`esp0`/`ss0`, etc.), control-transfer state (`cr3`, `eip`, `eflags`), general-purpose registers, segment selectors, and the I/O bitmap offset.
- `struct tss_segment_16`: models the 16-bit TSS used by older task-switching modes, with 16-bit stack pointers, instruction pointer, flags, registers, and selector fields.
- There are no functions or macros beyond the include guard; the file is purely declarative.

## Control Flow
There is no executable control flow in this file. Its effect is compile-time only: other KVM or x86 architecture code includes the header and relies on the field order and widths to interpret guest TSS memory correctly.

## Dependencies
- Implicit dependency on x86/Linux integer typedefs such as `u32` and `u16`, which must already be visible through the including translation unit.
- No direct includes are present, so this header assumes it is pulled into a context that has already established the required basic types.

## Integration Points
- Integrates with task-switch emulation and any VMX/SVM code that needs to inspect or synthesize guest TSS contents.
- The `io_map` field in `struct tss_segment_32` is especially relevant for I/O permission bitmap handling in x86 virtualization paths.
- Because this is a shared structural definition, any consumers across KVM's x86 backends can use it without backend-specific wrappers.

## Risks
- The file mirrors hardware layout directly, so any field-width or ordering mistake would silently corrupt guest task-state interpretation.
- Lack of explicit packing annotations means correctness depends on the natural layout matching the architectural layout; that is typically true here because the fields are declared in hardware order with architecture-sized integers, but it remains a structural contract.
- Because the header does not include its own type dependencies, accidental inclusion into the wrong context would fail at compile time.

## Test/Build Signals
- The strongest signal is successful compilation of x86 KVM code that consumes these structs.
- Runtime confidence comes indirectly from task-switch, SMM, and legacy protected-mode guest behavior rather than from file-local tests.
- No self-checks, assertions, or unit-test hooks exist in this header.
