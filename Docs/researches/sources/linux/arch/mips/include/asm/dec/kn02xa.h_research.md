# Research: sources/linux/arch/mips/include/asm/dec/kn02xa.h

## Purpose
Hardware info common to DECstation 5000/1xx systems. It acts as a board or SoC contract that platform code uses to describe address maps, interrupt bits, and feature wiring.

## Important APIs/Data Structures
Key structs include `struct pt_regs`. Exported entry points include `dec_kn02xa_be_init()`, `dec_kn02xa_be_handler()`, `dec_kn02xa_be_interrupt()`. The macro surface is anchored by `KN02XA_SLOT_BASE`, `KN02XA_MER`, `KN02XA_MSR`, `KN02XA_MEM_CONF`, `KN02XA_EAR`, `KN02XA_BOOT0`, `KN02XA_MEM_INTR`, `KN02XA_MER_RES_28`, `KN02XA_MER_RES_17`, `KN02XA_MER_PAGERR`.

## Control Flow
The header itself does not own a full execution path; instead it declares entry points such as `dec_kn02xa_be_init()`, `dec_kn02xa_be_handler()`, `dec_kn02xa_be_interrupt()`, and surrounding architecture code supplies the sequencing.

## Dependencies
Direct dependencies are `asm/dec/ioasic_addrs.h`, `linux/interrupt.h`.

## Integration Points
DECstation board setup, memory/error handling, and interrupt code are the main consumers.

## Risks
Bitfield and address definitions are easy to misuse because most semantics are macro-encoded and not type-checked. Since implementations live elsewhere, declaration drift can cause subtle ABI or prototype mismatches.

## Test/Build Signals
The header is 84 lines long, which suggests how much low-level contract surface downstream builds need to parse. Compile failures in includers are the first signal for signature, type, or inline-logic regressions. Runtime confidence usually depends on platform-specific boot and device initialization succeeding, since many values are hardware-facing.
