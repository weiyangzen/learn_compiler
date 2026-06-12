# Research: sources/linux/drivers/net/ethernet/intel/ixgbe/ixgbe_x540.h

## Purpose

This header declares the X540-specific ixgbe entry points implemented in `ixgbe_x540.c`. It gives other driver files access to X540 invariant setup, media/link handling, reset/start operations, LED blinking, software/firmware semaphore operations, and EEPROM parameter initialization.

## Important APIs/Data Structures

- Includes `ixgbe_type.h`, so all declarations use the shared `struct ixgbe_hw`, `ixgbe_link_speed`, and `enum ixgbe_media_type` contracts.
- Declares X540 setup and lifecycle functions: `ixgbe_get_invariants_X540`, `ixgbe_reset_hw_X540`, `ixgbe_start_hw_X540`, and `ixgbe_init_eeprom_params_X540`.
- Declares link/media functions: `ixgbe_get_media_type_X540` and `ixgbe_setup_mac_link_X540`.
- Declares LED controls: `ixgbe_blink_led_start_X540` and `ixgbe_blink_led_stop_X540`.
- Declares semaphore controls: `ixgbe_acquire_swfw_sync_X540`, `ixgbe_release_swfw_sync_X540`, and `ixgbe_init_swfw_sync_X540`.

## Control Flow

The file is a declaration-only interface. Its prototypes are consumed by X540 operation-table setup and by any shared ixgbe code that needs direct access to X540 generation helpers. At runtime, most calls reach these functions indirectly through `struct ixgbe_mac_operations`, `struct ixgbe_eeprom_operations`, or `struct ixgbe_info`; the header ensures those functions can be referenced where the X540 operation tables are built.

## Dependencies

- Depends directly on `ixgbe_type.h` for `struct ixgbe_hw`, link-speed aliases, media enums, and the shared hardware contract.
- Indirectly depends on kernel boolean and fixed-width integer types made available through the ixgbe type header and Linux kernel includes.
- The declarations must remain synchronized with the definitions in `ixgbe_x540.c`.

## Integration Points

- `ixgbe_x540.c` includes this header and implements every declared function.
- Probe and MAC-family selection code can use these declarations while constructing or referencing the X540 `struct ixgbe_info`.
- Generic ixgbe code uses the exposed semaphore and lifecycle functions through operation tables, so this header forms the narrow public interface of the X540 implementation module.

## Risks

- `ixgbe_setup_mac_link_X540` is declared twice with the same signature. This is harmless to C compilation but is an API hygiene issue that can confuse readers and mechanical tooling.
- Any prototype drift from `ixgbe_x540.c` would break the build or, worse, hide an intended operation-table signature change.
- Because this header pulls in the very broad `ixgbe_type.h`, files including it also inherit the full ixgbe hardware contract and its compile-time coupling.

## Test/Build Signals

- The main build signal is successful compilation of `ixgbe_x540.c` and any code including `ixgbe_x540.h`, proving prototype definitions match.
- Operation-table initialization in `ixgbe_x540.c` is an indirect signal that the declared signatures still align with `struct ixgbe_mac_operations` and related contracts.
- A lightweight static check could flag duplicate declarations and ensure each exported X540 prototype has exactly one matching implementation.
