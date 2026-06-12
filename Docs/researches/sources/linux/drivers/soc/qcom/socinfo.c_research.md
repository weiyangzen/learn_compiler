# Research: sources/linux/drivers/soc/qcom/socinfo.c

## Purpose
Registers Qualcomm SoC identity information with the Linux soc bus by reading the SMEM hardware/software build ID block. With debugfs enabled, it exposes decoded socinfo fields, PMIC information, chip ID strings, and image-version table entries.

## Important APIs/Data Structures
- `struct qcom_socinfo` holds the registered `soc_device`, attributes, and debugfs state.
- `struct soc_id` plus the large `soc_id[]` table maps Qualcomm numeric IDs from `dt-bindings/arm/qcom,ids.h` to machine names.
- `struct socinfo_params` is a host-endian debugfs cache for version-dependent fields.
- `struct smem_image_version` describes per-image name/variant/OEM records read from SMEM image-version tables.
- Debugfs helpers include `QCOM_OPEN`, `DEFINE_IMAGE_OPS`, `qcom_show_*`, and `socinfo_debugfs_init()`.

## Control Flow
`qcom_socinfo_probe()` obtains `SMEM_HW_SW_BUILD_ID`, allocates context, fills `soc_device_attribute` with family `Snapdragon`, machine name from the ID table, numeric `soc_id`, revision derived from `info->ver`, and optional serial number when the SMEM item is large enough. It registers the soc device, initializes debugfs, feeds the raw SMEM block into the randomness pool, and stores driver data.

`socinfo_debugfs_init()` creates `/sys/kernel/debug/qcom_socinfo`, decodes fields according to `info->fmt` with fallthrough across socinfo format versions, and adds files only for fields supported by the available SMEM format and size. It also scans named image-version indices, switching from SMEM table 469 to table 667 at index 32. Removal unregisters the soc device and removes debugfs recursively.

## Dependencies
Uses Qualcomm SMEM, soc bus (`soc_device_register`), debugfs/seq_file when `CONFIG_DEBUG_FS` is enabled, endian helpers for little-endian firmware data, `dt-bindings/arm/qcom,ids.h`, and kernel randomness seeding.

## Integration Points
- Platform alias/name: `qcom-socinfo`; the driver has no OF match table in this file and is expected to be instantiated by Qualcomm platform setup.
- Userspace integration is through `/sys/devices/soc*` attributes and optional debugfs files under `qcom_socinfo`.
- Other code may use the soc bus identity rather than parsing SMEM directly.

## Risks
The soc ID table must stay synchronized with firmware and DT binding IDs; unknown IDs fall back to a formatted `Unknown` machine string. Debugfs parsing is highly version dependent and guards only some variable-size arrays with `info_size`. Image-version SMEM table layout assumptions can expose empty or stale strings if firmware format changes.

## Test/Build Signals
Build with `CONFIG_QCOM_SMEM` and debugfs optionally enabled. Runtime success is indicated by a registered `Snapdragon` soc device, correct soc ID/revision strings, no `Couldn't find socinfo` error, and populated debugfs fields matching the firmware-reported `info_fmt`.
