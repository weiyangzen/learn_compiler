# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/isp_v4_1_0.h

## Purpose

This header defines the ISP v4.1.0 resource constants and exports the function used to install ISP v4.1.0 callbacks on an `amdgpu_isp` object.

## Important APIs/data structures

The public API is `void isp_v4_1_0_set_isp_funcs(struct amdgpu_isp *isp);`. Constants include `MAX_ISP410_MEM_RES`, `MAX_ISP410_SENSOR_RES`, `MAX_ISP410_INT_SRC`, `ISP410_PHY0_OFFSET`, `ISP410_PHY0_SIZE`, `ISP410_I2C0_OFFSET`, `ISP410_I2C0_SIZE`, `ISP410_GPIO_SENSOR_OFFSET`, and `ISP410_GPIO_SENSOR_SIZE`.

The header includes `amdgpu_isp.h` for ISP data structures and `ivsrcid/isp/irqsrcs_isp_4_1.h` for ISP interrupt source IDs.

## Control flow

There is no runtime control flow. The constants guide resource construction in `isp_v4_1_0.c`, and callers invoke `isp_v4_1_0_set_isp_funcs` before using the ISP callbacks.

## Dependencies

Dependencies are AMDGPU ISP structures and the ISP 4.1 interrupt source ID definitions. The offset and size constants are hardware ABI values consumed by MFD resource setup.

## Integration points

The header connects AMDGPU ISP setup code with the v4.1.0 implementation and supplies the resource geometry for child devices. Capture, I2C, and GPIO/pinctrl resource construction in the C file depends directly on these constants.

## Risks

Incorrect offsets or sizes would expose the wrong MMIO windows to child drivers. `MAX_ISP410_INT_SRC` must match the interrupt source array length in the C file. Any mismatch between resource counts and allocation sizes can lead to missing resources or memory corruption.

## Test/build signals

Build signals include successful compilation of `isp_v4_1_0.c` and any setup code including this header. Runtime validation should confirm child device resources match expected ISP v4.1.0 register ranges and all eight interrupt sources map successfully.
