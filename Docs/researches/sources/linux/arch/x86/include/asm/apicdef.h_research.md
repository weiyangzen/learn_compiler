# Research: sources/linux/arch/x86/include/asm/apicdef.h

## Purpose
Collects the APIC register layout, delivery-mode constants, bit masks, and field extraction macros used by APIC programming code.

## Important APIs/Data Structures
Notable macros/constants: `_ASM_X86_APICDEF_H`, `IO_APIC_DEFAULT_PHYS_BASE`, `APIC_DEFAULT_PHYS_BASE`, `IO_APIC_SLOT_SIZE`, `APIC_DELIVERY_MODE_FIXED`, `APIC_DELIVERY_MODE_LOWESTPRIO`, `APIC_DELIVERY_MODE_SMI`, `APIC_DELIVERY_MODE_NMI`, `APIC_DELIVERY_MODE_INIT`, `APIC_DELIVERY_MODE_EXTINT`, `APIC_ID`, `APIC_LVR`.

## Control Flow
There is no runtime control flow here; it is a pure register-definition header consumed by APIC setup, interrupt routing, and diagnostic code.

## Dependencies
Direct dependencies are `linux/bits.h`. These headers provide the types, config knobs, compiler barriers, or adjacent architecture facilities that this interface builds on.

## Integration Points
Integration is compile-time oriented: surrounding x86 code includes this file to pick up symbolic constants, feature flags, or layout rules tied to local APIC and interrupt-routing support.

## Risks
All consumers depend on exact register offsets and bit encodings. Any mismatch corrupts interrupt delivery semantics at the hardware boundary.

## Test/Build Signals
Relevant signals are compile-time coupling to 1 include(s), 129 macro/constant definition(s), header size of about 177 line(s). In practice, confidence comes from successful architecture builds that include this header and from any subsystem tests that execute the exposed paths.
