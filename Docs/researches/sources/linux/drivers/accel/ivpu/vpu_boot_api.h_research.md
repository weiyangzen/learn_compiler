# Research: sources/linux/drivers/accel/ivpu/vpu_boot_api.h

## Purpose
`vpu_boot_api.h` is the shared boot-time firmware ABI contract between the IVPU kernel driver and firmware image/build tooling. It defines boot API versioning, firmware image header layout, boot-mode constants, and boot-parameter structures.

## Important APIs/data structures
- Version macros: `VPU_BOOT_API_VER_MAJOR`, `VPU_BOOT_API_VER_MINOR`, `VPU_BOOT_API_VER_PATCH`, `VPU_BOOT_API_VER_INDEX`.
- Firmware image constants: `VPU_FW_HEADER_SIZE`, `VPU_FW_HEADER_VERSION`, `VPU_FW_VERSION_SIZE`, `VPU_FW_API_VER_NUM`.
- `struct vpu_firmware_header` describes the firmware binary header, including load address, entry point, API version table, runtime memory requirements, and preemption-buffer sizing metadata.
- Boot constants include `VPU_BOOT_TYPE_COLDBOOT`, `VPU_BOOT_TYPE_WARMBOOT`, `VPU_BOOT_PARAMS_MAGIC`, `VPU_SCHEDULING_MODE_OS`, and `VPU_SCHEDULING_MODE_HW`.
- `struct vpu_boot_params` (later in the file) is the key runtime structure used to pass boot mode and save/restore information between firmware and the driver.

## Control flow
- The header itself is declarative, but it governs real control flow in the driver:
  firmware loading reads `struct vpu_firmware_header`,
  PM code chooses cold or warm boot with the boot-type constants,
  and warm-boot resume inspects `struct vpu_boot_params` to find the restore return address.
- Version fields are meant to be packed into the firmware header’s API version table and validated for compatibility.

## Dependencies
- The file is protocol-only and uses packed C structures rather than kernel-specific runtime helpers.
- It is consumed by both host-driver code and firmware/image-generation tooling.

## Integration points
- `ivpu_pm.c` uses boot-mode constants and reads `struct vpu_boot_params` from firmware-owned memory during warm-boot preparation.
- Job submission code consults firmware-header preemption buffer sizing metadata indirectly through firmware state populated from this ABI.
- Firmware-loading paths rely on the image header layout to parse load addresses, entry point, and runtime footprint.

## Risks
- This is a binary ABI header. Field reordering, packing changes, or constant drift would break driver/firmware compatibility in ways the compiler cannot catch.
- Preemption-buffer fields are consumed by host-side sizing logic; misunderstanding the “2-job submission queue” assumption could lead to under/overallocation.
- The header notes that patch version changes should not affect compatibility, so consumers must resist using patch-level deltas as semantic gates.

## Test/build signals
- Build signal: shared consumers on both firmware and kernel sides must agree on packing and field sizes.
- Runtime signals include successful firmware header parsing, correct warm-boot entry-point discovery, and sane preemption-buffer sizing reported by firmware.
