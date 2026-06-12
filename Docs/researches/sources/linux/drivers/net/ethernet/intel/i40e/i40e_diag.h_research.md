# Research: sources/linux/drivers/net/ethernet/intel/i40e/i40e_diag.h

## Purpose
`i40e_diag.h` declares i40e diagnostic data structures and APIs. It defines loopback mode values, the register-test descriptor format, the exported register-test list, and prototypes for register and EEPROM diagnostics.

## Important APIs and Data Structures
- `enum i40e_lb_mode` maps driver loopback modes to AdminQ loopback constants for none, PHY local, PHY remote, and MAC local loopback.
- `struct i40e_diag_reg_test_info` describes a diagnostic register range with base offset, writable/testable mask, element count, and stride.
- `i40e_reg_list` is declared as an external sentinel-terminated register-test table.
- Public diagnostic functions are `i40e_diag_reg_test` and `i40e_diag_eeprom_test`.

## Control Flow
- This header has no executable control flow.
- Consumers use the register-test descriptor array to drive iteration over hardware registers in `i40e_diag.c`.

## Dependencies
- Includes `<linux/types.h>` for fixed-width kernel integer types.
- Includes `i40e_adminq_cmd.h` for AdminQ loopback constants used in `enum i40e_lb_mode`.
- Forward-declares `struct i40e_hw` to avoid pulling in full hardware structure definitions.

## Integration Points
- Used by diagnostic/self-test implementation and any ethtool test path that calls into i40e diagnostics.
- Loopback mode constants provide a shared vocabulary for diagnostic loopback commands and AdminQ requests.
- The exported `i40e_reg_list` lets tests or other modules inspect the same register coverage used by the diagnostic implementation.

## Risks
- Loopback enum values are tied directly to AdminQ constants; changes in AdminQ definitions affect diagnostic behavior.
- Register masks in the implementation must remain accurate for all supported hardware revisions.
- Because only prototypes are exposed here, callers must ensure the device is quiesced or otherwise safe before invoking diagnostics that may write registers.

## Test/Build Signals
- Build coverage validates compatibility with AdminQ loopback constants and diagnostic function definitions.
- Runtime signals are ethtool/self-test results from `i40e_diag_reg_test` and `i40e_diag_eeprom_test`.
