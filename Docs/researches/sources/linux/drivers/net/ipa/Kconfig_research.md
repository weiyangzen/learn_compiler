# Research: sources/linux/drivers/net/ipa/Kconfig

## Purpose
Kconfig entry controlling the Qualcomm IPA network driver. It declares when `CONFIG_QCOM_IPA` may be enabled and which helper subsystems are selected for IPA support.

## Important APIs/Data Structures
- Symbol: `QCOM_IPA`, a tristate option labeled "Qualcomm IPA support".
- Dependencies: `NET`, `QCOM_SMEM`, Qualcomm architecture or compile-test, `INTERCONNECT`, compatible remoteproc/QMP configurations.
- Selects: `QCOM_MDT_LOADER`, `QCOM_SCM`, and `QCOM_QMI_HELPERS`.

## Control Flow
Kconfig evaluates the dependency expression to decide whether the IPA option is visible/selectable. If enabled as built-in or module, selected helper symbols are forced according to normal Kconfig rules. The help text documents that IPA currently supports basic AP-to-modem network transport.

## Dependencies
- Networking core, Qualcomm SMEM, interconnect framework, Qualcomm remoteproc common code, AOSS QMP, MDT loader, SCM, and QMI helpers.
- Build-type coupling with `QCOM_Q6V5_COMMON` is documented in help text and should be checked when configuring.

## Integration Points
- Drives `obj-$(CONFIG_QCOM_IPA)` in the neighboring Makefile.
- Controls inclusion of IPA source objects, register data, version data, and related Qualcomm helper dependencies.
- Allows non-Qualcomm compile coverage through `COMPILE_TEST` when other dependency constraints are satisfied.

## Risks
- Kconfig `select` can enable helper code without exposing all of its own dependencies, so dependency changes in selected symbols require review.
- The documented requirement that selection type match `QCOM_Q6V5_COMMON` is not fully encoded as a hard dependency here.
- Small dependency changes can alter whether broad compile-test coverage catches IPA build failures.

## Test/Build Signals
- Run configuration checks for built-in, module, disabled, Qualcomm target, and `COMPILE_TEST` builds.
- Useful build signal is whether `CONFIG_QCOM_IPA=y/m` pulls in all objects from the Makefile without unresolved helper symbols.
