# Research: sources/linux/include/misc/altera.h

## Purpose
This header defines the small public interface for the Altera STAPL FPGA programming helper. It lets a caller provide JTAG I/O callbacks and firmware data to program or configure an Altera device.

## Important APIs and Data Structures
`struct altera_config` carries caller private device data, an action string, and a `jtag_io` callback that drives TMS/TDI and samples TDO. `altera_init()` is the single entry point. When the relevant Kconfig option or module build is enabled it is externally implemented; otherwise an inline stub warns that the driver is disabled and returns success.

## Control Flow
A caller fills `altera_config`, obtains a firmware blob, and calls `altera_init()`. The implementation consumes the firmware and drives JTAG through the callback. If support is not built, the stub logs a warning and performs no programming.

## Dependencies
The header references `struct firmware` and uses kernel logging in the disabled stub. It depends on `CONFIG_ALTERA_STAPL` or `CONFIG_ALTERA_STAPL_MODULE` to choose the real API versus the inline fallback.

## Integration Points
It integrates board or peripheral drivers with the Altera STAPL programming engine while leaving physical JTAG pin control to the caller through `jtag_io`.

## Risks
The disabled stub returns `0`, which can look like success unless callers account for configuration. The callback contract is low-level and hardware-specific; inverted signals or timing mistakes can misprogram the FPGA. The `action` pointer lifetime must cover the programming operation.

## Test and Build Signals
Build signals include both enabled and disabled Kconfig variants. Runtime validation should check that disabled builds emit the warning, enabled builds call the JTAG callback in expected sequences, firmware load errors propagate, and target FPGA state changes after programming.
