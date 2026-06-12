# Research: sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dce100/dce_clk_mgr.h

## Purpose
`dce_clk_mgr.h` declares the shared DCE clock-manager functions used by base DCE and later DCE generation-specific managers.

## Important APIs/Data Structures
It declares helpers for spread-spectrum adjustment, DP reference clock retrieval, required clock-state calculation, max pixel-clock calculation, construction, spread-spectrum info loading, DCE12 DP reference clock retrieval, DCE display clock setting, destruction, and DENTIST divider conversion.

## Control Flow
The header contains no executable flow. It exposes the common operations that DCE110/DCE112/DCE120 code calls while overriding generation-specific clock update behavior.

## Dependencies
It includes `dc.h` and relies on declarations of `clk_mgr`, `clk_mgr_internal`, `dc_context`, and `dc_state`. Implementations live primarily in `dce_clk_mgr.c`.

## Integration Points
DCE110, DCE112, and DCE120 clock managers include this header for shared logic. The generic clock-manager factory calls `dce_clk_mgr_construct` for base DCE families.

## Risks
The header exposes functions that operate on internal clock-manager structures; misuse with non-DCE/DCN-specific structs would be unsafe. Prototype drift affects several generation-specific files.

## Test/Build Signals
Compilation of DCE100, DCE110, DCE112, and DCE120 managers validates these prototypes. Runtime coverage is indirect through clock updates on DCE hardware.
