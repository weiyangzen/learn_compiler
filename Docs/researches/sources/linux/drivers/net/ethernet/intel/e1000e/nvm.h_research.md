# Research: sources/linux/drivers/net/ethernet/intel/e1000e/nvm.h

## Purpose

`nvm.h` declares the generic NVM helper interface used by e1000e hardware-family code and the main driver. It is a small boundary header for NVM acquisition, EERD reads, SPI writes, PBA/MAC helpers, checksum helpers, and release operations.

The header does not define data structures itself; it depends on `struct e1000_hw` and integer typedefs coming from the including driver headers.

## Important APIs/Data Structures

- `s32 e1000e_acquire_nvm(struct e1000_hw *hw)` and `void e1000e_release_nvm(struct e1000_hw *hw)` bracket exclusive NVM access.
- `s32 e1000e_poll_eerd_eewr_done(struct e1000_hw *hw, int ee_reg)` exposes the generic polling helper for register-driven NVM read/write completion.
- `s32 e1000e_read_nvm_eerd(struct e1000_hw *hw, u16 offset, u16 words, u16 *data)` declares the generic EERD read implementation.
- `s32 e1000e_write_nvm_spi(struct e1000_hw *hw, u16 offset, u16 words, u16 *data)` declares the generic SPI EEPROM writer.
- `s32 e1000_read_mac_addr_generic(struct e1000_hw *hw)` and `s32 e1000_read_pba_string_generic(struct e1000_hw *hw, u8 *pba_num, u32 pba_num_size)` declare generic identity-data readers.
- `s32 e1000e_validate_nvm_checksum_generic(struct e1000_hw *hw)` and `s32 e1000e_update_nvm_checksum_generic(struct e1000_hw *hw)` declare checksum operations.
- `s32 e1000e_valid_led_default(struct e1000_hw *hw, u16 *data)` is declared here but not implemented in `nvm.c`, indicating another file supplies the LED-default helper.
- `#define E1000_STM_OPCODE 0xDB00` exposes an NVM opcode constant to other e1000e code.

## Control Flow

This header participates at compile time rather than executing runtime control flow. Hardware-family setup code can assign these declared functions into `hw->nvm.ops` or call them directly. Main driver code then reaches the selected functions through higher-level wrappers such as `e1000_read_nvm()`, `e1000_write_nvm()`, or family-specific operation tables.

The expected runtime pattern for mutating or bit-banged NVM access is acquire, ready/poll/read/write, then release. Read-only identity helpers such as MAC and PBA reads are called during probe and logging paths after lower-level hardware initialization has established the relevant operation table.

## Dependencies

- `struct e1000_hw`, `s32`, `u8`, `u16`, and `u32` must already be visible to includers, normally through `e1000.h`.
- Implementations are primarily in `nvm.c`, with at least `e1000e_valid_led_default()` coming from another e1000e source file.
- Constants used by the implementations, including NVM offsets, register bits, and error codes, are supplied by the broader e1000e header set.

## Integration Points

- Hardware-family modules include this interface when building NVM operation tables.
- `netdev.c` relies on the generic helpers indirectly through operation wrappers for NVM checksum validation, MAC address reads, PBA string reads, EEPROM version reads, and Wake-on-LAN NVM fields.
- `nvm.c` must stay ABI-compatible with this header because callers use these prototypes across source files in the driver.

## Risks

- Since this header assumes core e1000e types are already declared, including it standalone would fail. It is intended for inclusion through the local driver header graph.
- Prototype drift between this header and implementation files would break the driver build or cause incorrect function pointer assignments.
- The declaration for `e1000e_valid_led_default()` without a same-file implementation makes it easy to miss that the symbol is resolved elsewhere.
- The exported SPI write API is low-level and persistent-state changing; callers need separate policy checks for write protection and checksum updates.

## Test/Build Signals

- A successful e1000e build verifies that all declared symbols are implemented exactly once and that includers see the required core types.
- Link-time failures around `e1000e_valid_led_default` or checksum/read/write helpers indicate a missing companion source file or mismatched build subset.
- Header hygiene can be checked by compiling all e1000e objects that include `e1000.h` and confirm no duplicate declarations or incompatible prototypes.
