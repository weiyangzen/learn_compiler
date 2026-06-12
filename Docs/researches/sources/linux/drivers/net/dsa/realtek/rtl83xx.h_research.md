# Research: sources/linux/drivers/net/dsa/realtek/rtl83xx.h

## Purpose
This header declares the common RTL83xx Realtek DSA support API used by bus-specific probe code and chip-specific switch drivers. It is the small contract between management-interface code, common Realtek state allocation, and variant drivers.

## Important APIs/Data Structures
`struct realtek_interface_info` contains two callbacks: `reg_read()` and `reg_write()`, both receiving a context pointer, register address, and value storage. Declared functions cover regmap locking, user MDIO setup, common probing, DSA switch registration/unregistration, shutdown/remove, and reset assert/deassert.

## Control Flow
There is no executable control flow in the header. The intended sequence is: a bus driver creates a `realtek_interface_info`, calls `rtl83xx_probe()`, then calls `rtl83xx_register_switch()`. Chip setup may call `rtl83xx_setup_user_mdio()`. Remove/shutdown paths call the corresponding unregister or shutdown helpers, while reset helpers can be used by common probe or chip-specific logic.

## Dependencies
The header forward-uses kernel types such as `struct dsa_switch`, `struct realtek_priv`, `struct device`, and `u32`; including files must provide the needed declarations, typically via `realtek.h` and DSA/kernel headers. It has no direct include dependencies besides its include guard.

## Integration Points
`rtl83xx.c` implements all declarations. `rtl8365mb.c` and `rtl8366rb.c` include this header for lock helpers and user MDIO setup. Bus wrappers such as Realtek SMI and MDIO probes depend on the probe/register/remove/shutdown APIs.

## Risks
Because the header is intentionally minimal, it relies on include order for several type declarations. The `realtek_interface_info` abstraction assumes simple synchronous 16-bit register transactions; richer bus behavior would need API expansion. Lock helpers expose the common regmap mutex directly, so misuse can deadlock if called around already locked regmap operations.

## Test/Build Signals
The main signal is successful compilation of common, SMI, MDIO, and chip-specific Realtek objects with no missing type declarations or symbol mismatches. Runtime validation is indirect through successful common probe, DSA registration, and chip PHY access paths.
