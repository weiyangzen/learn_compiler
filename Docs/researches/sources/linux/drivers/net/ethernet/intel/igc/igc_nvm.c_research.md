# Research: sources/linux/drivers/net/ethernet/intel/igc/igc_nvm.c

## Purpose
`igc_nvm.c` implements the IGC driver's basic non-volatile memory access helpers. It reads NVM words through the EERD register, extracts the permanent MAC address from receive-address registers, validates the NVM checksum, and computes/writes a replacement checksum through the NVM operation table.

## Important APIs/data structures
- `igc_read_nvm_eerd(struct igc_hw *hw, u16 offset, u16 words, u16 *data)` is the exported EERD read routine. It validates the requested word range against `hw->nvm.word_size`, starts each read with `IGC_NVM_RW_REG_START`, polls completion, and returns 16-bit words.
- `igc_read_mac_addr(struct igc_hw *hw)` reads `IGC_RAL(0)` and `IGC_RAH(0)` into `hw->mac.perm_addr`, then copies the permanent address to `hw->mac.addr`.
- `igc_validate_nvm_checksum(struct igc_hw *hw)` sums NVM words from zero through `NVM_CHECKSUM_REG` using `hw->nvm.ops.read()` and requires the result to equal `NVM_SUM`.
- `igc_update_nvm_checksum(struct igc_hw *hw)` sums all words before the checksum register, computes `NVM_SUM - checksum`, and writes that one word with `hw->nvm.ops.write()`.
- `igc_poll_eerd_eewr_done()` is a local helper that polls either `IGC_EERD` or `IGC_EEWR` for `IGC_NVM_RW_REG_DONE`, waiting up to 100000 attempts with 5 microsecond delays.

## Control flow
The low-level EERD read path validates arguments first: offset must be inside `nvm->word_size`, the requested count must fit, and `words` cannot be zero. For each requested word it programs the EERD address/start fields, waits for the done bit with `igc_poll_eerd_eewr_done()`, then extracts the returned word from the EERD data field.

Checksum validation is intentionally simple and delegates actual reads to the active NVM ops table. It loops over the checksum-covered range, aborts on the first read failure, accumulates 16-bit data into a 16-bit checksum, and reports `-IGC_ERR_NVM` if the final sum is not `NVM_SUM`. Checksum update uses the same delegated read path and then calls the delegated write hook, so the file does not directly implement EEPROM write sequencing beyond the generic poll helper.

MAC address reading does not read NVM words directly. It assumes reset or hardware initialization has populated RAL/RAH entry zero and decodes the little-endian low four bytes and high two bytes into the hardware address fields.

## Dependencies
The file includes `igc_mac.h` and `igc_nvm.h`. It depends on `struct igc_hw`, `struct igc_nvm_info`, `hw->nvm.ops.read`, `hw->nvm.ops.write`, `hw->mac.perm_addr`, `hw->mac.addr`, register access macros `rd32()` and `wr32()`, register identifiers `IGC_EERD`, `IGC_EEWR`, `IGC_RAL()`, `IGC_RAH()`, and NVM constants such as `IGC_NVM_RW_ADDR_SHIFT`, `IGC_NVM_RW_REG_START`, `IGC_NVM_RW_REG_DONE`, `IGC_NVM_RW_REG_DATA`, `NVM_CHECKSUM_REG`, and `NVM_SUM`.

## Integration points
- `igc_probe()` in `igc_main.c` validates NVM through `hw->nvm.ops.validate()` when flash is present and reads the MAC address through the MAC operation table when no platform MAC address is supplied.
- The operation table installed by device invariants is expected to point NVM read/validate/update callbacks at these routines or compatible wrappers.
- Shared MAC initialization depends on `hw->mac.addr` and `hw->mac.perm_addr` being populated before `eth_hw_addr_set()` and default receive-address filter setup.
- Diagnostic and maintenance paths that update the NVM checksum rely on the delegated write operation rather than direct writes in this file.

## Risks
- `igc_read_nvm_eerd()` protects against out-of-range reads, but a bad `hw->nvm.word_size` from invariants would still make valid/invalid decisions wrong.
- The polling loop can stall for up to roughly 500 ms per attempted read/write completion, so callers must not invoke it on latency-sensitive paths without considering hardware failure modes.
- `igc_update_nvm_checksum()` requires `hw->nvm.ops.write` to be valid and correctly serialized. This file does not check for a missing write callback.
- `igc_read_mac_addr()` trusts RAL/RAH entry zero and byte layout. If hardware reset/init did not load the receive address registers, the driver can publish an invalid MAC address and fail probe later.
- Checksum arithmetic intentionally uses a 16-bit accumulator. Changing its type or promotion behavior could alter wraparound semantics expected by the NVM format.

## Test/build signals
- Build signals are unresolved symbols or type errors around NVM and MAC register constants, `struct igc_hw`, `hw->nvm.ops`, and `rd32()`/`wr32()`.
- Probe-time validation should accept devices with a valid checksum and reject invalid NVM with the `"The NVM Checksum Is Not Valid"` error path from the caller.
- MAC read testing should verify that RAL/RAH bytes become `hw->mac.perm_addr`, `hw->mac.addr`, and eventually `netdev->dev_addr` in the expected order.
- Fault-injection or hardware-error tests should exercise EERD timeout, delegated read failure during checksum validation, and delegated write failure during checksum update.
