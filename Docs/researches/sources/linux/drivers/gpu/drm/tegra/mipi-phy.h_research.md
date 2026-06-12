# Research: sources/linux/drivers/gpu/drm/tegra/mipi-phy.h

## Purpose
`mipi-phy.h` defines the D-PHY timing structure and helper prototypes shared by Tegra MIPI display code.

## Important APIs/data structures
`struct mipi_dphy_timing` contains nanosecond timing parameters such as `clkprepare`, `clksettle`, `hsprepare`, `hszero`, `hssettle`, `hstrail`, `lpx`, turnaround timings, initialization time, and wakeup time. The declared helpers are `mipi_dphy_timing_get_default()` and `mipi_dphy_timing_validate()`.

## Control flow
The header has no executable logic. It defines the contract for callers: allocate or provide a timing structure, fill it from defaults or platform data, then validate it against the D-PHY timing rules before hardware programming.

## Dependencies
This header is self-contained apart from standard C type availability through including translation units. The implementation lives in `mipi-phy.c`.

## Integration points
Display PHY or DSI code can include this header to share common timing calculations. It prevents each output driver from carrying independent copies of D-PHY spec formulas.

## Risks
The structure records raw integer nanosecond values with no embedded unit or validity marker. Callers must keep `period` units consistent with the helper implementation. Misspelled field names such as `taget` are part of the ABI within this source tree and should not be casually renamed without updating users.

## Test/build signals
Compilation validates declarations against the implementation. Runtime or unit testing should validate default timings over supported link rates and negative tests for each boundary constraint.
