# Research: sources/linux/include/linux/mfd/ocelot.h

## Purpose

This header provides helper functions for obtaining regmaps from platform resources in Ocelot MFD and non-MFD configurations. It hides the difference between a child device with its own memory resource and a child device that refers to a parent-provided regmap by named `IORESOURCE_REG`.

## Important APIs/Data Structures

`ocelot_regmap_from_resource_optional()` is the main helper. It first requests an `IORESOURCE_MEM` resource at the given index, maps it with `devm_ioremap_resource()`, and creates an MMIO regmap with `devm_regmap_init_mmio()`. If no memory resource exists and the platform device has a parent, it looks for an `IORESOURCE_REG` resource and returns `dev_get_regmap(dev->parent, res->name)`. Missing optional resources return `NULL`; mapping failures return error pointers.

`ocelot_regmap_from_resource()` wraps the optional helper and converts a missing resource into `ERR_PTR(-ENOENT)`, making it suitable for required resources.

## Control Flow

The control flow is a two-stage fallback. Direct MMIO resources are preferred. If absent, the helper treats the device as an MFD child and asks the parent for a named regmap. Error-pointer propagation is preserved for failed MMIO mapping; `NULL` is reserved for optional absence; the required wrapper normalizes optional absence to `-ENOENT`.

## Dependencies

The header includes kernel error, errno, ioport, platform-device, regmap, and type headers. It depends on platform resource APIs, device-managed MMIO mapping, MMIO regmap initialization, parent regmap lookup, and Linux error-pointer conventions.

## Integration Points

Drivers for Ocelot-related blocks can call these helpers during probe to support both standalone platform devices and MFD child devices with the same code. Parent MFD devices must expose named regmaps matching `IORESOURCE_REG` resource names. The supplied `regmap_config` controls width, stride, and access policy for direct MMIO mappings.

## Risks

Optional absence and real errors are intentionally different return states; callers must use `IS_ERR()` and `NULL` correctly. Parent-regmap fallback depends on resource names matching the parent's registered regmap names. The helper avoids noisy invalid-resource messages by using `platform_get_resource()` instead of mapping helpers for discovery, so missing resources may be silent unless the caller treats them as required with `ocelot_regmap_from_resource()`.

## Test/Build Signals

Build signals include successful compilation of Ocelot drivers using both helper variants. Runtime signals include successful direct MMIO regmap creation for standalone devices, successful parent regmap lookup for MFD children, `NULL` for absent optional resources, and `-ENOENT` from the required wrapper when no usable resource exists.
