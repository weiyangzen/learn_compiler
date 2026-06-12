# Research: sources/linux/drivers/usb/typec/tcpm/tcpci_mt6370.c

## Purpose

This file implements the platform driver for the MediaTek/Richtek MT6370 TCPCI-compatible USB Type-C Port Controller. It retrieves a parent regmap, validates the TCPC vendor ID, applies a register initialization patch, registers a generic TCPCI port, optionally controls source VBUS through a regulator, adjusts auto-idle around VCONN, and wires the platform IRQ and wake IRQ into TCPCI/TCPM.

Compared with the MT6360 driver, this file adds vendor-ID validation, optional regulator-backed `set_vbus`, a `set_vconn` callback, auto-discharge disconnect support, and managed cleanup for TCPCI port unregister.

## Important APIs and Data Structures

- `struct mt6370_priv`: per-device state containing the device pointer, optional `vbus` regulator, registered `struct tcpci *`, and embedded `struct tcpci_data`.
- `mt6370_reg_init`: ordered register patch used by `regmap_register_patch()` during TCPCI initialization. Entries include reset, PHY/timing, timeout, DRP, and `SYSCTRL8` setup with programmed delays.
- `mt6370_tcpc_init()`: applies the register patch, reads `TCPC_BCD_DEV`, and applies a `TCPC_FAULT_CTRL` workaround for device ID `MT6370_TCPC_DID_A`.
- `mt6370_tcpc_set_vconn()`: clears `MT6370_AUTOIDLE_MASK` when VCONN is enabled and restores auto-idle when VCONN is disabled.
- `mt6370_tcpc_set_vbus()`: enables or disables the optional `vbus` regulator based on TCPCI source state.
- `mt6370_check_vendor_info()`: validates `TCPC_VENDOR_ID` against `MT6370_VENDOR_ID`.
- Core APIs include `tcpci_register_port()`, `tcpci_unregister_port()`, `tcpci_irq()`, `dev_pm_set_wake_irq()`, and `devm_add_action_or_reset()`.

## Control Flow

`mt6370_tcpc_probe()` allocates `struct mt6370_priv`, obtains the parent regmap, validates the vendor ID, resolves the first platform IRQ, sets TCPCI flags and callbacks, optionally obtains a `vbus` regulator, registers the TCPCI port, installs a managed unregister action, requests a threaded IRQ, marks the device wakeup-capable, and registers the IRQ as the wake IRQ.

During TCPCI initialization, `mt6370_tcpc_init()` applies `mt6370_reg_init` using `regmap_register_patch()`, reads the TCPC device BCD value, and writes `TCPC_FAULT_CTRL = 0x80` only for device ID revision A.

`mt6370_irq_handler()` forwards alerts directly into `tcpci_irq(priv->tcpci)`. There is no local interrupt decoding.

`mt6370_tcpc_set_vbus()` first checks regulator state. If VBUS is enabled and the requested state is not source, it disables the regulator; if VBUS is disabled and source mode is requested, it enables the regulator; otherwise it leaves the regulator unchanged.

Remove clears wake IRQ state and disables device wakeup. TCPCI unregister is handled by the managed action registered during probe.

## Dependencies

The driver depends on Linux platform-device, interrupt, module, mod-devicetable, wake IRQ, regmap, regulator, TCPM, and TCPCI APIs. It requires a parent regmap and a platform IRQ. Device matching uses `"mediatek,mt6370-tcpc"`.

A `vbus` regulator is optional. If `devm_regulator_get_optional()` succeeds, the driver provides `set_vbus`; if it fails, the TCPCI port is registered without local VBUS source control.

## Integration Points

The TCPCI integration is via `struct tcpci_data`:

- `auto_discharge_disconnect = 1` advertises automatic discharge on disconnect.
- `init = mt6370_tcpc_init` applies the vendor register patch.
- `set_vconn = mt6370_tcpc_set_vconn` coordinates auto-idle with VCONN state.
- `set_vbus = mt6370_tcpc_set_vbus` is installed only when the optional `vbus` regulator is available.

Interrupt integration is delegated entirely to the generic TCPCI core through `tcpci_irq()`. Power-management integration uses both `device_init_wakeup()` and `dev_pm_set_wake_irq()`.

## Risks

- Vendor-ID validation is strict. Any compatible device reporting a different `TCPC_VENDOR_ID` will fail probe with `-ENODEV`.
- The optional regulator path silently omits `set_vbus` if the regulator lookup fails, including for errors other than absence. That keeps probe tolerant but can hide board-description problems.
- `mt6370_tcpc_set_vbus()` ignores the `sink` argument and only keys off `source`, so sink-specific regulator behavior is not represented.
- The register patch contains fixed magic values and delays; future silicon revisions may need different settings.
- The revision-A `TCPC_FAULT_CTRL` special case depends on the raw `TCPC_BCD_DEV` value read matching host endianness expectations for `regmap_raw_read()`.
- The IRQ handler has no guard for `priv->tcpci` being unavailable, relying on probe ordering and managed cleanup.

## Test and Build Signals

Build signals include successful compilation with `CONFIG_PM`, wake IRQ, regulator, platform-device, regmap, TCPCI, and TCPM support.

Runtime validation should include parent-regmap lookup, vendor-ID read success and match, register-patch application, revision-A fault-control write when applicable, TCPCI port registration, threaded IRQ forwarding into `tcpci_irq()`, wake-IRQ registration and cleanup, optional `vbus` regulator enable/disable transitions, and VCONN toggling that updates `MT6370_REG_SYSCTRL8`.
