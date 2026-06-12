# Research: sources/linux/drivers/pmdomain/qcom/Kconfig

## Purpose
This Kconfig menu exposes Qualcomm PM-domain-related drivers: CPR, RPMh power domains, and SMD RPM power domains.

## Important APIs/Data Structures
The symbols are `QCOM_CPR`, `QCOM_RPMHPD`, and `QCOM_RPMPD`. This file encodes dependency and selection metadata rather than C structures. CPR selects OPP and regmap; RPMPD selects generic PM domains and OF genpd support.

## Control Flow
Kconfig evaluates dependencies and determines whether the sibling Makefile builds `cpr.o`, `rpmhpd.o`, or `rpmpd.o`. All three are tristate, allowing built-in or module builds when dependencies are satisfied.

## Dependencies
`QCOM_CPR` depends on `ARCH_QCOM || COMPILE_TEST` and `HAS_IOMEM`. `QCOM_RPMHPD` depends on `QCOM_RPMH` and `QCOM_COMMAND_DB`. `QCOM_RPMPD` depends on PM, OF, and `QCOM_SMD_RPM`, and selects generic PM-domain support.

## Integration Points
This menu connects platform messaging stacks and voltage/performance domain drivers to the build. CPR integrates with CPU OPP adjustment; RPMh and RPM PM-domain drivers communicate performance states to firmware-managed voltage rails.

## Risks
Dependency omissions would produce link failures or unusable drivers. Help text has a minor wording issue (`CPUfrequency`) but no functional effect. Module names in help text should stay aligned with Makefile outputs.

## Test/Build Signals
Build tests should enable each symbol under valid dependency combinations and confirm the corresponding object is compiled. Negative tests should confirm Kconfig prevents RPMh without command DB and RPMPD without SMD RPM.
