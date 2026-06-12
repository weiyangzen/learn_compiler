# Research: sources/linux/arch/x86/include/asm/uv/uv_irq.h

## Purpose
Declares the UV-specific IRQ routing interface and a local IO-APIC route-entry layout used by the UV interrupt setup code.

## Important APIs/Data Structures
The main data structure is `struct uv_IO_APIC_route_entry`, a bitfield representation of vector, delivery mode, trigger, mask, and 32-bit destination fields. The file also defines UV IRQ affinity modes `UV_AFFINITY_ALL`, `UV_AFFINITY_NODE`, and `UV_AFFINITY_CPU`, plus the APIs `uv_setup_irq()` and `uv_teardown_irq()`.

## Control Flow
UV interrupt code calls `uv_setup_irq()` to create an interrupt route with a requested name, target policy, and destination information, and later calls `uv_teardown_irq()` to remove it. The route-entry struct gives the UV code a private view of IO-APIC programming fields if it needs to construct or inspect routes directly.

## Dependencies
The header assumes x86 fixed-width integer types are available and conceptually depends on the UV hub/IO-APIC interrupt infrastructure elsewhere in the architecture code.

## Integration Points
It integrates UV platform support with x86 interrupt routing, especially where UV hardware wants node- or CPU-scoped affinity semantics beyond generic IRQ setup. The route-entry layout mirrors IO-APIC hardware programming expectations.

## Risks
The explicit comment about eliminating the struct if a generic version appears suggests duplication risk with generic IO-APIC code. Bitfield layouts tied to hardware registers are also easy to miscompile or misuse if assumptions about packing or endianness are violated.

## Test/Build Signals
Build success only confirms the declarations match UV IRQ implementation sites. Runtime validation would involve successful UV interrupt setup/teardown and correct routing behavior for all three affinity scopes.
