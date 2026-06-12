# Research: sources/linux/net/bluetooth/Kconfig

## Purpose
This Kconfig file defines the Bluetooth subsystem configuration menu and the feature symbols that control which Bluetooth protocol and helper modules are built.

## Important APIs/data structures
The important symbols for this subset are `BT`, `BT_BREDR`, `BT_LE`, `BT_LE_L2CAP_ECRED`, `BT_6LOWPAN`, `BT_LEDS`, `BT_MSFTEXT`, `BT_AOSPEXT`, `BT_DEBUGFS`, `BT_SELFTEST`, `BT_SELFTEST_ECDH`, `BT_SELFTEST_SMP`, and `BT_FEATURE_DEBUG`. It also sources submenus for RFCOMM, BNEP, HIDP, and drivers.

## Control flow
Kconfig evaluation starts at `menuconfig BT`. Selecting `BT` pulls in crypto primitives required by the core, including ECDH support used by LE secure connections. `BT_BREDR` gates classic Bluetooth protocols and sources the BNEP submenu. `BT_LE` gates LE features, and `BT_6LOWPAN` depends on both `BT_LE` and generic `6LOWPAN`.

## Dependencies
`BT` cannot be enabled on S390 and depends on RFKILL availability or absence. It selects or implies crypto helpers such as CRC16, AES, CMAC, SHA256, and ECDH. `BT_DEBUGFS` requires `DEBUG_FS`; `BT_LEDS` requires LED class support; self-tests require `DEBUG_KERNEL`.

## Integration points
The Makefile consumes these symbols to include objects such as `6lowpan.o`, `aosp.o`, `coredump.o`, and the BNEP subdirectory. `aosp.h` uses `CONFIG_BT_AOSPEXT` to compile either real declarations or static inline stubs.

## Risks
Feature combinations matter. Code guarded by `CONFIG_BT_AOSPEXT`, `CONFIG_BT_BNEP_*`, `CONFIG_DEV_COREDUMP`, or `CONFIG_BT_6LOWPAN` can be missed if only a single default configuration is built. `BT_6LOWPAN` depends on external 6LoWPAN support, so enabling Bluetooth alone is not enough.

## Test/build signals
Useful build checks include `BT=y`, `BT=m`, `BT_BNEP=m`, `BT_6LOWPAN=m`, `BT_AOSPEXT=y`, and `DEV_COREDUMP=y` combinations. Configuration should result in the expected objects from `Makefile` and BNEP's sub-Makefile.
