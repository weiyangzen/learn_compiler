# Research: sources/linux/drivers/mfd/qcom-spmi-pmic.c

## Purpose

This file is the Qualcomm SPMI PMIC core. It creates an SPMI regmap, loads and caches PMIC revision metadata, handles PMICs represented by one or two USIDs, exports revision lookup for child drivers, and populates child devices from device tree.

## Important APIs/Data Structures

- `struct qcom_spmi_dev` stores the number of USIDs in a PMIC instance and the cached `struct qcom_spmi_pmic` revision data.
- `pmic_spmi_id_table[]` maps many Qualcomm PMIC compatibles to one or two USIDs.
- `qcom_pmic_get_base_usid()` locates the base USID sibling for function devices under a secondary USID.
- `pmic_spmi_load_revid()` reads PMIC type, subtype, revision, optional fab ID, and applies revision quirks.
- `qcom_pmic_get()` is an exported helper returning cached PMIC revision data for a child device.

## Control Flow

- `pmic_spmi_probe()` initializes an extended SPMI regmap and allocates context.
- It loads `num_usids` from match data. If the device USID is the base USID, it reads revision registers directly; otherwise it locates the base sibling and copies already-loaded revision data under `pmic_spmi_revid_lock`.
- Probe stores driver data under the same mutex and then calls `devm_of_platform_populate()` for PMIC function children.
- `pmic_spmi_remove()` clears driver data under the mutex so secondary-USID probes or child lookups do not read stale revision context.

## Dependencies

- Depends on SPMI, regmap SPMI extended access, OF matching/population, mutexes, and Qualcomm PMIC subtype definitions from `<soc/qcom/qcom-spmi-pmic.h>`.
- Child drivers depend on `qcom_pmic_get()` for variant-specific behavior.
- The PMIC node hierarchy must place sibling USIDs under the same SPMI bus node with a `reg` property.

## Integration Points

- Child devices are ordinary OF platform children under each SPMI PMIC node.
- Secondary USID function devices defer probing until the base USID has registered and cached revision data.
- `qcom_pmic_get()` validates that a caller's parent matches the PMIC compatible table before returning revision data.
- Revision quirks normalize PM8941/PM8226 early major versions and PM8110 minor revision reporting for downstream consumers.

## Risks

- Base-USID discovery only supports one- or two-USID PMICs; wider layouts would need new logic.
- If base USID registration order is delayed, secondary devices return `-EPROBE_DEFER`; incorrect DT sibling addresses could defer or fail permanently.
- `pmic_spmi_load_revid()` returns success if `PMIC_TYPE` is not the expected value, leaving mostly default revision data.
- Global revision locking protects drvdata publication but does not validate child lifetime beyond normal device references.

## Test/Build Signals

- Build signal: exported `qcom_pmic_get()` must link for Qualcomm child PMIC function drivers.
- Probe signal: debug output can show subtype, compatible name, and normalized major/minor revision.
- DT signal: multi-USID PMICs should probe secondary USID nodes only after their base USID is available.
- Runtime signal: child calls to `qcom_pmic_get()` should return non-error pointers for PMIC children and `-EINVAL` for non-PMIC parents.
