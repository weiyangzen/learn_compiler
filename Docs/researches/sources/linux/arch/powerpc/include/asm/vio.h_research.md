# Research: sources/linux/arch/powerpc/include/asm/vio.h

## Purpose
Declares the PowerPC virtual I/O bus abstraction used on pSeries-style systems, including device/driver objects, entitlement accounting, and PFO helper interfaces.

## Important APIs/Data Structures
- Key macros: _ASM_POWERPC_VIO_H, VETH_MAC_ADDR, VETH_MCAST_FILTER_SIZE, h_vio_signal(ua,, VIO_IRQ_DISABLE, VIO_IRQ_ENABLE, VIO_CMO_MIN_ENT, VIO_BASE_PFO_UA
- Declared types: struct iommu_table, struct vio_pfo_op, enum vio_dev_family, struct vio_dev, enum vio_dev_family, struct device, struct vio_driver, struct device_driver
- Exported declarations: int (*probe)(struct vio_dev *dev, const struct vio_device_id *id);; void (*remove)(struct vio_dev *dev);; void (*shutdown)(struct vio_dev *dev);; unsigned long (*get_desired_dma)(struct vio_dev *dev);; extern void vio_unregister_driver(struct vio_driver *drv);; extern int vio_cmo_entitlement_update(size_t);; extern void vio_cmo_set_dev_desired(struct vio_dev *viodev, size_t desired);; extern void vio_unregister_device(struct vio_dev *dev);

## Control Flow
This is a declarative header rather than an executing translation unit. Control flow is realized in downstream code that includes it: compile-time guards select the relevant ABI or architecture branch, and the resulting macros, inline helpers, or structure layouts steer runtime behavior elsewhere.

## Dependencies
- Includes: #include <linux/errno.h>, #include <linux/device.h>, #include <linux/dma-mapping.h>, #include <linux/mod_devicetable.h>, #include <linux/scatterlist.h>, #include <asm/hvcall.h>
- Notable compile-time symbols: _ASM_POWERPC_VIO_H, VETH_MAC_ADDR, VETH_MCAST_FILTER_SIZE, h_vio_signal(ua,, VIO_IRQ_DISABLE, VIO_IRQ_ENABLE, VIO_CMO_MIN_ENT, VIO_BASE_PFO_UA, vio_register_driver(driver), to_vio_driver(__drv)

## Integration Points
Included by PowerPC kernel code that needs this architecture-specific interface. Direct includes: #include <linux/errno.h>, #include <linux/device.h>, #include <linux/dma-mapping.h>, #include <linux/mod_devicetable.h>, #include <linux/scatterlist.h>, #include <asm/hvcall.h>

## Risks
Because this file defines architecture-local constants or inline behavior, small mistakes can be amplified across many call sites. Conditional compilation is a recurring risk because inactive branches may not be exercised often.

## Test/Build Signals
Build signals come from compiling PowerPC objects that include this header. Runtime signals depend on the subsystems using the exported helpers or constants, especially on configuration branches represented in the file.
