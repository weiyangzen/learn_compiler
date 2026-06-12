# Research: sources/linux/arch/mips/include/asm/kvm_types.h

## Purpose
This header defines MIPS architecture-specific constants, types, and low-level interfaces. It is a central virtualization contract for MIPS KVM state and exit handling.

## Important APIs/Data Structures
The macro surface is anchored by `KVM_ARCH_NR_OBJS_PER_MEMORY_CACHE`.

## Control Flow
There is no executable control flow in the header body. Downstream code derives behavior from macro-defined register fields, addresses, and feature selectors such as `KVM_ARCH_NR_OBJS_PER_MEMORY_CACHE`.

## Dependencies
Direct dependencies are kept minimal with local declarations and standard kernel types.

## Integration Points
The MIPS KVM implementation treats this header as a primary contract for VCPU state, CP0 register numbering, and exit behavior.

## Risks
Bitfield and address definitions are easy to misuse because most semantics are macro-encoded and not type-checked.

## Test/Build Signals
The header is 7 lines long, which suggests how much low-level contract surface downstream builds need to parse. Because the file is mostly declarative, useful validation comes from successful architecture builds plus runtime bring-up on the relevant platform family.
