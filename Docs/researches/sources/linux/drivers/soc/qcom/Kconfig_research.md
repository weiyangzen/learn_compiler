# Research: sources/linux/drivers/soc/qcom/Kconfig

## Purpose
This Kconfig file declares the Qualcomm SoC driver menu, including IPC, resource database, interconnect monitor, inline crypto, cache accessor, and many related platform services.

## Important APIs/Data Structures
Symbols relevant to this work item include `QCOM_COMMAND_DB`, `QCOM_APR`, `QCOM_ICC_BWMON`, `QCOM_INLINE_CRYPTO_ENGINE`, and `QCOM_KRYO_L2_ACCESSORS`. The file also defines supporting symbols such as `QCOM_PDR_HELPERS`, `QCOM_PDR_MSG`, `QCOM_QMI_HELPERS`, `QCOM_SCM`, and other SoC services used by neighboring drivers.

## Control Flow
Kconfig presents a "Qualcomm SoC drivers" menu and sets dependency/select relationships. For example, APR depends on `RPMSG` and `NET` and selects PDR helpers; BWMON selects `PM_OPP` and `REGMAP_MMIO`; Command DB depends on OF reserved memory; Inline Crypto selects SCM; Kryo L2 accessors are an ARM64 bool gated by Qualcomm or compile-test builds.

## Dependencies
Dependencies span architecture gating, RPMSG, NET, OF reserved memory, OPP, regmap MMIO, SCM, SPMI, mailbox, SMEM, debugfs, and QMI/PDR support. The symbols are intentionally mixed between user-visible tristates and hidden helper symbols.

## Integration Points
The sibling Makefile maps these symbols to objects such as `apr.o`, `cmd-db.o`, `icc-bwmon.o`, `qcom_ice.o`, and `kryo-l2-accessors.o`. Other subsystems depend on these symbols to obtain Qualcomm resource IDs, audio DSP routing, bandwidth votes, inline encryption support, and indirect L2 register access.

## Risks
Hidden helper symbols must be selected consistently by visible drivers; missing selects can produce link or runtime probe failures. Some dependencies permit `COMPILE_TEST`, so compile coverage may exceed real hardware coverage. Optional relationships such as `QCOM_RPMH` with `QCOM_COMMAND_DB || !QCOM_COMMAND_DB` allow build flexibility but shift readiness handling into runtime code.

## Test/Build Signals
Run config combinations for built-in and modular APR, Command DB, BWMON, and ICE. Confirm selected helper symbols are enabled and that `make olddefconfig` does not drop required dependencies when symbols are modules.
