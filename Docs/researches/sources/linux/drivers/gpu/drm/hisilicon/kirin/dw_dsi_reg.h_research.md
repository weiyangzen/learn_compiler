# Research: sources/linux/drivers/gpu/drm/hisilicon/kirin/dw_dsi_reg.h

## Purpose
- Defines DesignWare MIPI DSI controller and D-PHY test-interface registers used by the Kirin DSI driver.
- Provides bitfield enums and a small update helper for programming DSI PHY, DPI, video mode, and timing registers.

## Important APIs/Data Structures
- Register constants cover core power, PHY interface/reset/test/status, clock manager, DPI color/polarity, video timing, packet size, LP clock control, mode configuration, and timeout/timer registers.
- D-PHY test-address constants cover clock/data lane timing and PLL configuration registers.
- Enums define DPI color coding, DSI video mode type, and command/video work mode values.
- `dw_update_bits()` updates masked bit ranges at a register address.

## Control Flow
- No standalone runtime flow exists. `dw_drm_dsi.c` calls `dw_update_bits()` and uses these constants while enabling the encoder and programming DSI mode timing.

## Dependencies
- Depends on MMIO accessors and bit macros being included by the C file.
- Encodes the DesignWare DSI v1.02 register ABI expected by the Kirin platform integration.

## Integration Points
- Included only by the Kirin DSI implementation in this work item.
- The register layout is the shared contract between PHY calculation code and hardware programming code.

## Risks
- Wrong D-PHY test addresses or timer masks can leave the PHY unlocked or unable to enter high-speed mode.
- `MASK(x)` uses `BIT(x) - 1`, so callers must pass valid bit widths and avoid overflow-prone values.
- `dw_update_bits()` is read-modify-write and assumes no concurrent register writers for the same fields.

## Test/Build Signals
- Compile coverage verifies names and helper signature.
- Runtime DSI bring-up, PHY lock status, and correct panel timings indirectly validate these constants.
