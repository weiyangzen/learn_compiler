# Research: sources/linux/drivers/phy/qualcomm/phy-qcom-qmp-usb43-pcs-v8.h

## Purpose

This header defines register offsets for the Qualcomm QMP USB4/USB3 PCS v8 block. It is a hardware address catalog used by QMP PHY drivers and init tables to program PCS reset, status, power, lock-detect, receiver-detect, alignment, TX/RX, and equalization registers.

## Important APIs/Data Structures

- The file exposes preprocessor constants only; it declares no C functions, structs, or executable data.
- The include guard is `QCOM_PHY_QMP_USB43_PCS_V8_H_`.
- Core control/status offsets include `QPHY_V8_USB43_PCS_SW_RESET`, `QPHY_V8_USB43_PCS_PCS_STATUS1`, `QPHY_V8_USB43_PCS_POWER_DOWN_CONTROL`, and `QPHY_V8_USB43_PCS_START_CONTROL`.
- Link bring-up and detection offsets include `QPHY_V8_USB43_PCS_POWER_STATE_CONFIG1`, lock-detect config registers, `QPHY_V8_USB43_PCS_REFGEN_REQ_CONFIG1`, `QPHY_V8_USB43_PCS_RX_SIGDET_LVL`, and receiver-detect delay registers.
- Data-path tuning offsets include rate slew, sync timing, RX config, alignment detect config, PCS TX/RX config, and EQ config registers.

## Control Flow

- There is no runtime control flow in this header.
- Compile-time users include the header and reference the offset macros in `QMP_PHY_INIT_CFG()` tables or register-layout arrays.
- At runtime, another driver combines a mapped PCS base address with these offsets and writes or reads the target register through MMIO helpers.

## Dependencies

- The header depends only on the C preprocessor and the SPDX/GPL context.
- It is intended to be included by Qualcomm QMP PHY drivers that already provide MMIO access, table-walking helpers, and hardware sequencing.
- The offsets are meaningful only for USB4/USB3 PCS v8 hardware whose register map matches this catalog.

## Integration Points

- QMP USB or combo PHY drivers can use these macros when adding v8 USB4/3-compatible initialization tables and PCS status/control layouts.
- The macro naming follows the existing Qualcomm QMP header convention, allowing side-by-side use with older PCS USB headers such as v4 through v8 USB3-only catalogs.
- Device Tree does not reference this header directly; the selected compatible chooses driver configuration tables that reference these offsets.

## Risks

- Offset macros are untyped constants. A typo in a table can compile while writing the wrong hardware register.
- This header is specific to `USB43` PCS v8 naming and should not be mixed with similarly named USB3 PCS v8 offsets unless the hardware documentation confirms compatibility.
- Because there is no executable code, regressions usually appear only through downstream driver build failures or PHY bring-up failures.

## Test/Build Signals

- Build signal: consumers compile only if the include guard and macro names match the names used in driver tables.
- Runtime signal: successful PHY bring-up by a consumer driver using these offsets is the practical validation signal.
- Failure signal: unresolved macro names indicate integration drift; link-training timeouts or stuck PCS status can indicate incorrect offsets or use on the wrong hardware generation.
