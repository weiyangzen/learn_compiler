# Research: sources/linux/drivers/rtc/nvmem.c

## Purpose
`nvmem.c` is the RTC core helper for registering battery-backed NVMEM regions exposed by RTC chips. It standardizes ownership, parent device, and legacy fixed OF cell support before delegating to the NVMEM subsystem.

## Important APIs And Data Structures
- `devm_rtc_nvmem_register()` is the single exported API.
- `struct rtc_device` supplies the parent device and module owner.
- `struct nvmem_config` is filled in with `dev`, `owner`, and `add_legacy_fixed_of_cells`.
- `struct nvmem_device` is returned by `devm_nvmem_register()` and collapsed to an errno with `PTR_ERR_OR_ZERO()`.

## Control Flow
The helper rejects a NULL config with `-ENODEV`, binds the config to the RTC parent device, records the RTC module owner, enables legacy fixed OF cell parsing, and calls `devm_nvmem_register()`. Registration errors are logged against the parent device and propagated.

## Dependencies
- NVMEM consumer/provider APIs from `<linux/nvmem-consumer.h>`.
- RTC core types from `<linux/rtc.h>`.
- Device-managed lifetime from the driver core.

## Integration Points
- RTC drivers with SRAM or battery-backed RAM, such as `rtc-abx80x.c`, call this helper after allocating their `rtc_device`.
- Device tree consumers can reference fixed NVMEM cells attached to the RTC parent because `add_legacy_fixed_of_cells` is enabled.
- Lifetime is tied to the parent device through devm cleanup, matching RTC driver removal.

## Risks
- The function mutates the caller-provided `nvmem_config`; callers should not assume those fields remain untouched.
- Passing the wrong RTC parent or owner would make the NVMEM device appear under the wrong device or module lifetime, but this helper centralizes that policy.
- NULL config returns `-ENODEV`, which is easy to confuse with absent hardware rather than a caller bug.

## Test/Build Signals
- Build coverage depends on RTC and NVMEM support being enabled.
- Runtime signals are the `"failed to register nvmem device for RTC"` error and successful NVMEM cell appearance under sysfs/devicetree consumers.
- Driver-level tests should exercise NVMEM reads/writes and removal cleanup from a chip that calls this helper.
