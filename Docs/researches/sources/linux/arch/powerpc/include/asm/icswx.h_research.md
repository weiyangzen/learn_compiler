# Research: sources/linux/arch/powerpc/include/asm/icswx.h

## Purpose
Defines the data structures and inline launcher for the ICSWX coprocessor request instruction. It is the software contract for POWER coprocessor/NX request blocks.

## Important APIs/Data Structures
- `struct coprocessor_completion_block`, `struct coprocessor_status_block`, `struct data_descriptor_entry`, `struct nx_fault_stamp`, and `struct coprocessor_request_block` model the full request/completion/status memory layout.
- `CCB_*`, `CSB_*`, `DDE_*`, `CRB_*`, `CCW_*`, and `ICSWX_*` constants define field encodings and condition-code results.
- `icswx(__be32 ccw, struct coprocessor_request_block *crb)` issues the instruction and returns CR0 status bits.

## Control Flow
- Callers populate a 128-byte aligned `coprocessor_request_block`, including embedded DDEs, CCB, and CSB.
- `icswx()` verifies the CRB size at build time, executes the `PPC_ICSWX` instruction, then reads CR with `mfcr` and returns the top CR0 nibble.
- Completion status is then interpreted through the CSB/CCB fields.

## Dependencies
- Depends on `asm/ppc-opcode.h` for the instruction mnemonic macro and on big-endian type definitions.
- The comments reference POWER coprocessor architecture documents as the authoritative ABI source.

## Integration Points
- Used by NX/VA S style accelerators and any POWER coprocessor client that submits CRBs directly.
- The same structures are noted as shared with VAS-NX flows.

## Risks
- Alignment, endianness, and structure layout must match hardware exactly.
- The request path mixes instruction return codes with in-memory completion/status fields, so callers must interpret both correctly.

## Test/Build Signals
- `BUILD_BUG_ON(sizeof(*crb) != 128)` is the main compile-time structural check.
- Runtime validation requires real coprocessor hardware or emulation capable of exercising CRB/CSB completion paths.
