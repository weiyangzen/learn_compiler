# Research: sources/linux/drivers/ufs/host/ufs-qcom.c

## Purpose
This file is the Qualcomm UFS host controller variant driver. It adapts the generic UFSHCD platform core to Qualcomm controller revisions, PHY/reset/clock/interconnect wiring, inline crypto, MCQ/ESI, debug register dumping, link power negotiation, device quirks, and newer firmware-managed controllers such as SA8255P.

## Important APIs and Data Structures
The central entry is `ufs_qcom_probe()`, which selects `ufs_hba_qcom_vops` or SoC-specific `ufs_qcom_drvdata` ops before calling `ufshcd_pltfrm_init()`. Runtime state lives in `struct ufs_qcom_host` from `ufs-qcom.h`. Major variant callbacks include `ufs_qcom_init()`, `ufs_qcom_exit()`, `ufs_qcom_hce_enable_notify()`, `ufs_qcom_link_startup_notify()`, `ufs_qcom_pwr_change_notify()`, `ufs_qcom_clk_scale_notify()`, `ufs_qcom_suspend()`, `ufs_qcom_resume()`, `ufs_qcom_device_reset()`, MCQ helpers, RX FOM/EOM helpers, and TX equalizer hooks. ICE support is wired through `ufs_qcom_ice_init()` and `blk_crypto_ll_ops`.

## Control Flow
Probe delegates common MMIO/IRQ allocation to `ufshcd_pltfrm_init()`, after which the UFS core calls the Qualcomm vops. Normal init allocates variant state, registers an optional reset controller, obtains PHY and interconnect paths, reads controller revision, marks critical clocks, initializes lane clocks, sets capabilities and quirks, derives host power parameters, initializes ICE, enables clocks, and configures the test bus. Firmware-managed init skips much of the PHY/reset/interconnect path and sets conservative power levels. Link startup, HCE enable, power-change, clock-scaling, suspend/resume, and reset paths are all callback-driven by the UFS core.

## Dependencies
The file depends on `ufshcd-pltfrm.c`, UFSHCD core APIs, Qualcomm-specific register definitions in `ufs-qcom.h`, device tree or ACPI matching, PHY, reset, GPIO, interconnect, OPP/clock scaling, MSI/platform-MSI for ESI, and optional Qualcomm ICE crypto support.

## Integration Points
It exports a platform driver named `ufshcd-qcom` with OF matches for generic Qualcomm, SM8550/SM8650, and SA8255P plus ACPI `QCOM24A5`. It integrates with the generic UFS core through `struct ufs_hba_variant_ops`, with blk-crypto through ICE callbacks, with debug facilities through register dumps/test bus, and with MCQ through resource/runtime queue setup callbacks.

## Risks
The file is highly timing- and revision-sensitive: wrong controller revision handling, clock-cycle calculation, PHY gear selection, or gear-limit parsing can cause link startup failures. Optional resources are not all optional on every SoC, so device tree and ACPI descriptions must match the selected vops. ICE and ESI setup can fail late and interact with suspend/resume or interrupt teardown. Firmware-managed paths intentionally bypass normal hardware sequencing, making accidental use on non-firmware-managed controllers risky.

## Test and Build Signals
Build coverage requires the Qualcomm UFS host configuration and the shared platform UFS objects. Runtime signals include successful `ufshcd_pltfrm_init()`, link startup, negotiated HS gear/rate, clock scaling transitions, suspend/resume, device reset, MCQ queue operation where enabled, ICE crypto registration, and absence of test bus, PHY, interconnect, or ESI setup warnings in boot logs.
