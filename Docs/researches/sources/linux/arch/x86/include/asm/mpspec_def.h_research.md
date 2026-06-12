# Research: sources/linux/arch/x86/include/asm/mpspec_def.h

## Purpose
Defines the raw Intel MultiProcessor Specification table layouts and enumerations that the x86 MP parser consumes.

## Important APIs/Data Structures
- `struct mpf_intel`, `struct mpc_table`, `struct mpc_cpu`, `struct mpc_bus`, `struct mpc_ioapic`, `struct mpc_intsrc`, `struct mpc_lintsrc`, and `struct mpc_oemtable` mirror the firmware table formats.
- Constants such as `SMP_MAGIC_IDENT`, `MPC_SIGNATURE`, `MP_*` entry types, `CPU_*` flags, bus-type strings, and `enum mp_irq_source_types` define the parser vocabulary.
- `enum mp_bustype` gives the small normalized bus classification used in the parser/runtime code.

## Control Flow
- There is no runtime logic here; the file acts as the binary schema for legacy SMP firmware tables.

## Dependencies
- The only build sensitivity is the optional `MAX_MPC_ENTRY` limit on 32-bit kernels.

## Integration Points
- Consumed by MP table discovery and parsing code in the x86 boot/SMP path.
- Also serves as the shared format reference for any code that needs to inspect or update MP tables.

## Risks
- These structures are firmware-layout sensitive. Field reordering or type changes would instantly break table parsing.
- The spec is old and hardware-specific, so the main risk is preserving compatibility with legacy machines rather than evolving the interface.

## Test/Build Signals
- The comments and structure field names closely follow Intel MP specification wording, which is the main fidelity signal for the header.
- Successful legacy SMP table parsing is the practical test/build signal.
