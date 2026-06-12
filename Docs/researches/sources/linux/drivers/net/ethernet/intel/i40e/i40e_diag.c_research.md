# Research: sources/linux/drivers/net/ethernet/intel/i40e/i40e_diag.c

## Purpose
`i40e_diag.c` implements basic hardware diagnostics for i40e. It performs masked register pattern tests over a curated register list and validates EEPROM/NVM integrity through the NVM control word and checksum helper.

## Important APIs and Data Structures
- Public APIs are `i40e_diag_reg_test(struct i40e_hw *hw)` and `i40e_diag_eeprom_test(struct i40e_hw *hw)`.
- `i40e_diag_reg_pattern_test` is the internal helper that writes test patterns, verifies masked readback, restores the original value, and verifies restoration.
- `i40e_reg_list` is a sentinel-terminated array of `struct i40e_diag_reg_test_info` entries containing base offset, writable/testable mask, element count, and stride.
- Pattern values are `0x5A5A5A5A`, `0xA5A5A5A5`, `0x00000000`, and `0xFFFFFFFF`.

## Control Flow
- `i40e_diag_reg_test` iterates `i40e_reg_list` until an offset of zero or a failure.
- For dynamically sized resources, it replaces configured element counts with `hw->func_caps.num_tx_qp` for queue transmit control and `hw->func_caps.num_msix_vectors - 1` for interrupt/vector queue registers when capabilities are nonzero.
- Each element offset is computed as base plus index times stride and passed to `i40e_diag_reg_pattern_test`.
- `i40e_diag_reg_pattern_test` writes each masked pattern to the register, checks readback under the same mask, restores the saved original register value, and fails with `-EIO` on mismatch.
- `i40e_diag_eeprom_test` reads `I40E_SR_NVM_CONTROL_WORD`; if the valid bit pattern is present, it calls `i40e_validate_nvm_checksum`, otherwise returns `-EIO`.

## Dependencies
- Includes `i40e_diag.h` and `i40e_prototype.h`.
- Uses register definitions such as `I40E_QTX_CTL`, `I40E_PFINT_ITR0`, `I40E_QINT_TQCTL`, and NVM constants from i40e headers.
- Uses `rd32`, `wr32`, `i40e_read_nvm_word`, `i40e_validate_nvm_checksum`, and `i40e_debug`.
- Depends on `hw->func_caps` for queue/vector counts.

## Integration Points
- Called by driver self-test or ethtool diagnostic paths outside this file.
- Debug output is gated through `I40E_DEBUG_DIAG` and `hw->debug_mask`.
- The exported `i40e_reg_list` can be referenced by other diagnostic code or tests because it is declared in `i40e_diag.h`.

## Risks
- Register pattern tests write live hardware registers; the selected masks must exclude destructive or read-only bits, and tests should run only when the device is in a safe diagnostic state.
- If dynamic capability counts are wrong or zero unexpectedly, tests can miss resources or compute invalid element counts.
- On pattern write failure, the helper returns immediately without restoring the original register value for that failure path, which matters if a write partially changed the register before failed readback.
- EEPROM test only proceeds when the NVM control word matches the expected valid bit pattern.

## Test/Build Signals
- Build coverage checks register macro availability and diagnostic prototypes.
- Runtime diagnostic success is a zero return from both register and EEPROM tests; failures should include `I40E_DEBUG_DIAG` messages when that mask is enabled.
- Validation should run on hardware states where diagnostic register writes are allowed and should verify the device remains operational after tests.
