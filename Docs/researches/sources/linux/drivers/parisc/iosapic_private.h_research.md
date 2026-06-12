# Research: sources/linux/drivers/parisc/iosapic_private.h

## Purpose
`iosapic_private.h` defines the private data structures and constants used by the PA-RISC IOSAPIC driver. It models firmware interrupt routing table entries and the driver's per-SAPIC/per-vector runtime state.

## Important APIs/Data Structures
- `struct irt_entry` mirrors the 16-byte I/O SAPIC interrupt routing entry returned by firmware.
- IRT constants define entry type, length, interrupt type, polarity, trigger mode, PCI pin/device encoding, and masks.
- `struct vector_info` stores the IOSAPIC owner, matching IRT entry, EOI register/data, transaction IRQ/address/data, status, and INTIN line.
- `struct iosapic_info` stores a linked-list node, remapped SAPIC address, physical HPA, vector array, vector count, status, and version.
- IA64-only local SAPIC aggregate types are retained under `__IA64__` but not used by PA-RISC builds.

## Control Flow
The header itself has no executable flow. `iosapic.c` fills `irt_entry` arrays from firmware, allocates `iosapic_info` instances during SAPIC registration, and initializes `vector_info` entries during IRQ fixup.

## Dependencies
It uses fixed-width Linux integer types and is private to the IOSAPIC implementation. Field comments encode dependencies on MP/SAL-derived routing table formats and PA-RISC transaction interrupt behavior.

## Integration Points
Only `iosapic.c` should include this file. If another driver needs these internals, the file comment says the relevant definitions should move to a common header rather than leaking this private contract.

## Risks
The structure layout is explicitly ordered for 64-bit packing, so changing field order can break firmware table interpretation or alignment assumptions. The header stores firmware polarity/trigger encodings directly; incorrect constants would program IRdT entries incorrectly.

## Test/Build Signals
Compile signals come through `iosapic.c`. Runtime validation is indirect: decoded IRT entries must match PCI slot/pin routing, and per-vector state must produce correct transaction IRQ and EOI behavior.
