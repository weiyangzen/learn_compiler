# Research: sources/linux/arch/mips/include/asm/sibyte/sb1250_ldt.h

## Purpose
This header defines the SB1250 HyperTransport/LDT interface layout, especially its Type 1 bridge configuration header and the associated link, SRI, error, and buffer-control registers. It is the symbolic interface for low-level host-bridge and HT link setup.

## Important APIs/Data Structures
Major exported groups are:
- Vendor/device constants `K_LDT_VENDOR_SIBYTE` and `K_LDT_DEVICE_SB1250`.
- `R_LDT_TYPE1_*` offsets for the bridge configuration header.
- Field families for device ID, command/status, class/revision, device header, bridge control, link control, link frequency, SRI command/control, error control/status, transmit buffer counts, and additional status.
- Enumerated values such as link frequencies and header type.

The primary data model is a PCI-like 32-bit configuration-header layout backed by many 32-bit bitfield macros.

## Control Flow
Typical implied runtime sequencing is:
1. Read the Type 1 header and device identification fields.
2. Enable memory/I/O/mastering behavior through command bits.
3. Configure bridge, link width, and link frequency controls.
4. Adjust SRI margins and synchronization parameters.
5. Monitor error and additional-status registers during link bring-up and operation.

Compile-time control flow is significant because PASS1/PASS2 and 112x revisions expose different SRI and status fields.

## Dependencies
The file only includes `asm/sibyte/sb1250_defs.h`, relying heavily on the 32-bit helper macros (`_SB_MAKEMASK_32`, `_SB_MAKEVALUE_32`, `_SB_GETVALUE_32`) and feature predicates.

## Integration Points
This header integrates with:
- Physical HT/PCI window definitions from the register-map headers.
- Interrupt-message encoding from `sb1250_int.h`, especially for HT/LDT interrupt delivery.
- Low-level bridge or host-controller code that treats the LDT block like a configuration space plus link-management engine.

## Risks
- HT/LDT configuration is protocol-critical. Wrong field values can prevent link training or create subtle reliability issues.
- PASS1 versus PASS2 behavior changes some bits and meanings, especially in SRI-related fields.
- The file mixes classic PCI bridge concepts and HT-specific extensions, so consumers need a clear mental model of which register family they are manipulating.

## Test/Build Signals
Relevant signals are:
- Compile coverage across early and later SB1250 feature masks.
- Successful assembly of configuration-space accesses using the defined offsets and 32-bit field helpers.
- Runtime or bring-up evidence that the configured link width/frequency and error reporting match expectations.
