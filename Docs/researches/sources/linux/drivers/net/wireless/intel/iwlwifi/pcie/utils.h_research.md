# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/pcie/utils.h

## Purpose
This header declares PCIe utility helpers shared by iwlwifi PCIe transport code. It exposes the register dump helper and provides inline masked register bit updates for common read-modify-write operations.

## Important APIs/data structures
The public declaration is `iwl_trans_pcie_dump_regs()`. Inline helpers are `_iwl_trans_set_bits_mask()`, `iwl_trans_clear_bit()`, and `iwl_trans_set_bit()`. They operate on `struct iwl_trans *`, a 32-bit register address, and a mask/value pair.

## Control flow
Callers use `iwl_trans_set_bit()` or `iwl_trans_clear_bit()` for single-mask updates. Both delegate to `_iwl_trans_set_bits_mask()`, which reads the register with `iwl_read32()`, clears masked bits, ORs the requested value, and writes the result with `iwl_write32()`. Debug builds warn if the requested value contains bits outside the mask.

## Dependencies
The header includes `iwl-io.h` for register accessors and expects `struct iwl_trans` definitions from surrounding transport includes. It depends on `CONFIG_IWLWIFI_DEBUG` only for the validation warning.

## Integration points
The helpers are used by PCIe transport code that needs compact, consistent masked CSR updates, including wake/access bits around host command submission. `utils.c` provides the dump implementation declared here.

## Risks
These helpers perform unlocked read-modify-write operations. Callers must hold any required transport register lock or otherwise guarantee that concurrent updates to the same register will not lose bits. Passing a broad mask can clear unrelated hardware state.

## Test/build signals
Build coverage comes from any PCIe iwlwifi source including this header. Runtime validation in debug builds is the `WARN_ON_ONCE(value & ~mask)` check. Functional signals are correct CSR bit transitions in host-command, power, and error-recovery paths.
