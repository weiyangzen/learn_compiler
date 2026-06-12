# Research: sources/linux/drivers/platform/chrome/cros_ec_vbc.c

## Purpose
This platform driver exposes the Chrome EC vboot context NVRAM block to userspace through a binary sysfs attribute. It lets userspace read and write the EC `EC_CMD_VBNV_CONTEXT` data used by verified boot state.

## Important APIs/Data Structures
The visible ABI is the `vbc/vboot_context` binary attribute created on the parent EC class device. `vboot_context_read` sends `EC_VBNV_CONTEXT_OP_READ` and returns the fixed 16-byte response block. `vboot_context_write` requires a full block-sized write, wraps it in `struct ec_params_vbnvcontext`, and sends `EC_VBNV_CONTEXT_OP_WRITE`.

The driver is identified as `cros-ec-vbc` and uses `struct cros_ec_dev` from the parent platform device to reach the underlying `struct cros_ec_device`.

## Control Flow
On probe, the driver fetches the parent EC device with `dev_get_drvdata(pd->dev.parent)` and creates the `vbc` attribute group under `ec_dev->class_dev.kobj`. Reads allocate a flex command buffer large enough for either the op field or response, set command/version/sizes, call `cros_ec_cmd_xfer_status`, copy the response into the sysfs buffer, and free the command. Writes validate that the user supplied exactly the EC block size, allocate a command buffer, fill operation and block data, send the command, and report the data size written.

## Dependencies
The file depends on Chrome EC command definitions, `cros_ec_cmd_xfer_status`, the EC dev class-device layout, platform-device binding, and sysfs binary attributes.

## Integration Points
The platform device is normally created by Chrome EC MFD/core code. Userspace sees the attribute under the Chrome EC class device rather than under this platform device, preserving the established EC sysfs layout.

## Risks
The sysfs callbacks ignore `pos` and always operate on the full EC block, so partial binary reads are not modeled beyond the bin-attribute layer's call shape. Writes reject anything except an exact full block. The read path intentionally allocates only enough request storage for the op field, so changes to EC parameter layout would require care.

## Test/Build Signals
Build requires Chrome EC protocol headers and platform driver support. Runtime tests should read exactly 16 bytes, reject short or long writes with `-EINVAL`, propagate EC command failures, verify sysfs group creation/removal, and confirm data persists through EC vboot context readback.
