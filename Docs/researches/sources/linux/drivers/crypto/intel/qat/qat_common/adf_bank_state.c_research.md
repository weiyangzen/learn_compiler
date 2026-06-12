# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_bank_state.c

## Purpose
This file implements save/restore of ring-bank CSR state. It snapshots ring head/tail/base/config registers plus bank interrupt, exception, and arbitration state, then restores them in a hardware-aware order after reset.

## Important APIs/Data Structures
Important structures are `adf_bank_state` and `ring_config`, and the key APIs are `adf_bank_state_save()` and `adf_bank_state_restore()`. The implementation also leans heavily on `adf_hw_csr_ops` supplied by family hw-data.

## Control Flow
Save flow reads all relevant bank and ring CSRs into the caller-provided state buffer. Restore flow replays ring bases and configs first, then TX/RX head/tail state with special handling for edge conditions, restores interrupt/arbiter state, and validates selected status registers against the saved state.

## Dependencies
It depends on family-provided CSR accessors and the ETR BAR accessor from the common driver helpers.

## Integration Points
It is the common backend behind the bank-state callbacks installed by newer family hw-data for reset recovery and similar preservation flows.

## Risks
The main risks are subtle restore ordering and incomplete validation. Hardware queue state is sensitive, so small changes can corrupt post-reset ring semantics.

## Test/Build Signals
Signals are explicit error logs on restore mismatch or exception state, and successful exported-symbol linkage. There are no self-tests.
