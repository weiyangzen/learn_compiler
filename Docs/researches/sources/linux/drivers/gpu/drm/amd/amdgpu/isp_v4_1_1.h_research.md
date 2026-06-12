# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/isp_v4_1_1.h

## Purpose
This header defines the public ISP v4.1.1 contract used by amdgpu ISP version-selection code. It exposes the function used to install ISP v4.1.1 callbacks and centralizes the v4.1.1 resource sizing and MMIO offsets used by the implementation.

## Important APIs/Data Structures
- `isp_v4_1_1_set_isp_funcs(struct amdgpu_isp *isp)` is the only exported function from this header.
- `MAX_ISP411_MEM_RES` and `MAX_ISP411_INT_SRC` define the capture MFD resource count: two memory resources plus eight interrupt resources.
- `ISP411_PHY0_OFFSET`/`ISP411_PHY0_SIZE`, `ISP411_I2C0_OFFSET`/`ISP411_I2C0_SIZE`, and `ISP411_GPIO_SENSOR_OFFSET`/`ISP411_GPIO_SENSOR_SIZE` describe the v4.1.1 child device MMIO windows.

## Control Flow
The header itself has no runtime control flow. Its role is compile-time binding: the main ISP version-selection code includes this header, calls `isp_v4_1_1_set_isp_funcs()`, and the `.c` file uses the offset constants when constructing MFD resources.

## Dependencies
It includes `amdgpu_isp.h` for `struct amdgpu_isp` and ISP platform structures, and `ivsrcid/isp/irqsrcs_isp_4_1.h` for ISP v4.1 interrupt source IDs consumed by the companion implementation.

## Integration Points
The key integration point is the callback setter, which bridges generic amdgpu ISP code to v4.1.1-specific MFD and PM-domain setup. The constants in this header must stay aligned with the register map used by the child drivers created in `isp_v4_1_1.c`.

## Risks
The offsets are hard-coded and are not self-validating. A mismatch between these constants and hardware register layout would produce incorrect child resources. The header also fixes the interrupt resource count at eight, so adding or removing ring-buffer interrupt sources requires coordinated changes in the implementation's `isp_4_1_1_int_srcid[]`.

## Test/Build Signals
Build success confirms that the header dependencies and callback prototype match the implementation. Runtime validation is indirect: child MFD devices should bind to the expected resource names and sizes, and ISP IRQ mappings should be created for all eight declared interrupt resources.
