# Research: sources/linux/drivers/net/ethernet/intel/e1000e/nvm.c

## Purpose

`nvm.c` implements generic nonvolatile-memory helpers for e1000e hardware. It provides low-level EEPROM/NVM access sequencing, EERD register reads, SPI writes, NVM acquisition/release, PBA string decoding, MAC address loading from receive-address registers, checksum validation/update, and generic NVM reload.

The file is not a complete NVM policy layer by itself. It supplies reusable implementations that are selected through `hw->nvm.ops` or called by higher-level wrappers/macros defined elsewhere in the e1000e driver.

## Important APIs/Data Structures

- `e1000e_acquire_nvm(struct e1000_hw *hw)` sets `E1000_EECD_REQ` and waits for `E1000_EECD_GNT`, giving the driver exclusive NVM access.
- `e1000e_release_nvm(struct e1000_hw *hw)` stops the active EEPROM command and clears the request bit.
- `e1000e_poll_eerd_eewr_done(struct e1000_hw *hw, int ee_reg)` polls `EERD` or `EEWR` until `E1000_NVM_RW_REG_DONE` is set.
- `e1000e_read_nvm_eerd(struct e1000_hw *hw, u16 offset, u16 words, u16 *data)` reads words through the memory-mapped `EERD` register after bounds checking.
- `e1000e_write_nvm_spi(struct e1000_hw *hw, u16 offset, u16 words, u16 *data)` writes one or more words to SPI EEPROM using bit-banged opcodes and page-boundary handling.
- `e1000_read_pba_string_generic(struct e1000_hw *hw, u8 *pba_num, u32 pba_num_size)` decodes either legacy numeric PBA words or a pointer-based ASCII PBA section.
- `e1000_read_mac_addr_generic(struct e1000_hw *hw)` reads `RAL(0)`/`RAH(0)` into `hw->mac.perm_addr` and `hw->mac.addr`.
- `e1000e_validate_nvm_checksum_generic()` and `e1000e_update_nvm_checksum_generic()` verify or rewrite the checksum word using the expected `NVM_SUM`.
- Static helpers `e1000_raise_eec_clk`, `e1000_lower_eec_clk`, `e1000_shift_out_eec_bits`, `e1000_shift_in_eec_bits`, `e1000_standby_nvm`, `e1000_stop_nvm`, and `e1000_ready_nvm_eeprom` implement the SPI/EEPROM signaling details.
- `struct e1000_hw` and its `hw->nvm` member provide NVM type, delay, opcode/address bit widths, page size, word size, and operation pointers.

## Control Flow

For EERD reads, callers enter `e1000e_read_nvm_eerd()`. The function rejects zero-length and out-of-range requests, writes an address plus start bit to `EERD` for each word, polls completion with `e1000e_poll_eerd_eewr_done()`, and extracts the returned data field.

For SPI writes, `e1000e_write_nvm_spi()` first validates the offset and length. It loops over words, acquiring the NVM for each write transaction through `nvm->ops.acquire`, waiting for the EEPROM ready bit through `e1000_ready_nvm_eeprom()`, issuing write-enable and write opcodes, shifting the byte address and byte-swapped word data onto EECD pins, stopping at SPI page boundaries, delaying for write completion, and releasing the NVM.

NVM acquisition is a register handshake. `e1000e_acquire_nvm()` sets the request bit, repeatedly reads `EECD` until the grant bit appears or attempts expire, and clears the request bit on failure. Release calls `e1000_stop_nvm()` to deassert SPI chip select and then clears the request bit.

The PBA reader first reads `NVM_PBA_OFFSET_0` and `NVM_PBA_OFFSET_1`. If the first word is not `NVM_PBA_PTR_GUARD`, it formats the two legacy words as a fixed hex string with a dash. If it is a guarded pointer, it reads the pointed length, validates the caller buffer, then reads and splits each 16-bit word into two ASCII bytes.

Checksum validation reads words 0 through `NVM_CHECKSUM_REG`, accumulates them, and expects the sum to match `NVM_SUM`. A special TGP case tolerates `NVM_CHECKSUM_UNINITIALIZED` in the checksum word. Checksum update reads all words before the checksum, computes `NVM_SUM - checksum`, and writes it through `e1000_write_nvm()`.

`e1000e_reload_nvm_generic()` delays briefly, sets `E1000_CTRL_EXT_EE_RST` in `CTRL_EXT`, and flushes the write so hardware reloads EEPROM contents.

## Dependencies

- Local driver header `e1000.h` supplies register names, bit definitions, constants such as `NVM_*`, error codes, `struct e1000_hw`, `struct e1000_nvm_info`, and register access wrappers.
- NVM operations depend on `hw->nvm.type`, `word_size`, `page_size`, `delay_usec`, `opcode_bits`, `address_bits`, and `hw->nvm.ops.acquire/release`.
- Higher-level wrappers such as `e1000_read_nvm()` and `e1000_write_nvm()` are used by PBA and checksum helpers and are expected to dispatch through the active NVM operation table.
- Kernel delay primitives `udelay()` and `usleep_range()` are used for register timing and EEPROM write completion windows.

## Integration Points

- Probe and diagnostic paths use NVM checksum validation, MAC address loading, PBA string formatting, EEPROM version reads, and Wake-on-LAN EEPROM fields.
- Hardware-family files can install these generic functions into `hw->nvm.ops` when a device uses compatible NVM access semantics.
- `netdev.c` indirectly relies on these helpers through `e1000_validate_nvm_checksum()`, `e1000e_read_mac_addr()`, `e1000_read_nvm()`, and `e1000_read_pba_string_generic()`.
- SPI write support is safety-sensitive because parameter handling in `param.c` can mark ICH NVM read-only; higher-level callers must respect those policies before invoking writes.

## Risks

- Bounds checks protect offsets and word counts, but callers must pass valid buffers sized for `words` or `pba_num_size`; this file assumes the pointer is usable except for explicit PBA null checking.
- SPI bit-banging depends on precise EECD bit ordering, delays, chip-select toggling, and address width behavior. Small changes can corrupt NVM writes.
- `e1000e_write_nvm_spi()` acquires/releases NVM per page-oriented transaction and sleeps after shifting data; changes to the loop or page-boundary condition risk partial writes.
- Updating NVM without a follow-up checksum update leaves an invalid checksum. The write routine documents this but does not enforce it.
- The TGP uninitialized-checksum exception intentionally hides a checksum failure for a known platform condition; broadening that logic would reduce NVM validation coverage.
- PBA string decoding has two formats with different buffer requirements. Off-by-one mistakes would affect device identification output.

## Test/Build Signals

- Build signals: compile with e1000e sources that include `e1000.h` constants and operation tables; missing symbols such as `e1000e_valid_led_default` may be defined in another scoped file and are only declared in `nvm.h`.
- Unit-style validation can mock `er32`/`ew32` and NVM op callbacks to exercise grant timeout, EERD polling success/failure, SPI page-boundary writes, and checksum math.
- Hardware smoke tests should verify valid checksum detection during probe, stable MAC address loading, PBA output in device logs, and no NVM access timeout messages.
- Negative tests should cover out-of-range offsets, zero-word reads/writes, too-small PBA buffers, invalid PBA section lengths, and forced EERD timeout.
- Any test that performs real SPI NVM writes must be restricted to disposable hardware or an emulator because an interrupted write or missing checksum update can corrupt persistent adapter configuration.
