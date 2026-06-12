# Research: sources/linux/drivers/phy/qualcomm/phy-qcom-qmp-pcie-qhp.h

## Purpose

This header defines register offsets for Qualcomm QHP PCIe Gen3 PHY blocks. It covers COM/PLL registers, lane analog/equalization registers, and PCS transmit/power-state registers used by QHP PCIe initialization tables in consuming drivers.

## Important APIs/Data Structures

- COM offsets cover SSC, bias/clock buffers, lock comparators, PLL control, fractional dividers, loop gain, VCO tune, clock select/dividers, common mode, and voltage-regulator clock division.
- Lane offsets cover driver controls, TX band/lane mode, parallel rate, CML/preamp/mixer controls, CTLE/DFE/VGA/equalization timing and gain, signal detect, UCDR, RX path, DCC, RSM, RX enable, and DLL high-data-rate controls.
- PCS offsets cover TX magnitude/post-cursor values, power-state configuration, and PCS TX/RX configuration.
- The header itself exposes only `#define` constants guarded by `QCOM_PHY_QMP_PCIE_QHP_H_`.

## Control Flow

- The file has no executable control flow.
- Consuming PCIe QMP/QHP drivers use these constants in register tables and sequencing code to program Gen3 PHY behavior.

## Dependencies

- A consuming driver must provide the MMIO bases for COM, lane, and PCS regions and the values to write.
- Table helpers such as those in `phy-qcom-qmp-common.h` can use these offsets, but this header does not require them directly.

## Integration Points

- The constants define the register namespace needed for PCIe Gen3 QHP PHY support.
- They complement C drivers that manage clocks, resets, regulators, lane resets, PIPE clocks, and PHY readiness polling.
- COM and lane namespaces are separated by naming convention, helping table authors target the correct MMIO region.

## Risks

- The header contains many dense hardware offsets without masks or field documentation; table authors must use correct values from hardware documentation.
- Mixing COM, lane, and PCS offsets against the wrong MMIO base can silently program unrelated registers.
- Gen3 signal integrity depends on many analog/equalization registers, so small table mistakes may appear only as intermittent link training failures.

## Test/Build Signals

- Build signal is successful constant resolution in a QHP PCIe PHY driver.
- Runtime validation should include PCIe Gen3 link training, equalization stability, low-power state transitions, and PIPE clock operation.
- Hardware debug should inspect PLL lock, signal detect, receiver adaptation, and PCS power-state behavior when links fail.
