# Research: sources/linux/drivers/misc/sgi-gru/gruhandles.h

## Purpose
Defines GRU memory map constants, handle layouts, addressing helpers, resource allocation units, and prototypes for kernel MCS handle operations.

## Important APIs/Data Structures
Key structures are `struct gru_tlb_fault_map`, `struct gru_tlb_global_handle`, `struct gru_tlb_fault_handle`, `struct gru_context_configuration_handle`, and `struct gru_control_block_extended`. Inline helpers compute GSEG, CBE, TFH, TGH, TFM, CCH, chiplet physical, and virtual addresses.

## Control Flow
No standalone runtime flow exists. The inline helpers are used throughout GRU code to convert base addresses, context numbers, and CBR indices into hardware handle pointers.

## Dependencies
Depends on `gru_instructions.h`, bit operations, and exact GRU hardware layout. Several iteration macros used with these structures are defined outside this listed file.

## Integration Points
Included by handle command code, fault handling, dumping, TLB purge, and context management. It is the central hardware layout contract for the GRU driver.

## Risks
Bitfield layout, packed CCH format, handle stride, and resource-count constants must match hardware. A visible syntax anomaly appears after `enum gru_tgh_state` in this snapshot (`};` followed by another `};`), which would be a build signal to investigate in this source tree.

## Test/Build Signals
Compile-time success is the first validation of structure syntax and dependencies. Runtime validation comes from successful context allocation, TLB drop-ins, global invalidations, and chiplet state dumps using these offsets.
