# Research: sources/linux/drivers/i2c/busses/i2c-nvidia-gpu.c

## Purpose
`i2c-nvidia-gpu.c` provides an I2C adapter for NVIDIA GPU PCI functions used to reach the USB Type-C/UCSI Cypress CCGx controller on GPU cards. It programs the GPU I2C master registers, exposes a constrained I2C adapter, and creates the CCGx UCSI I2C client automatically.

## Important APIs/Data Structures
`struct gpu_i2c_dev` stores the parent device, MMIO registers, `i2c_adapter`, and CCGx client pointer. Transfer helpers are `gpu_enable_i2c_bus()`, `gpu_i2c_check_status()`, `gpu_i2c_start()`, `gpu_i2c_stop()`, `gpu_i2c_write()`, `gpu_i2c_read()`, and `gpu_i2c_xfer()`. PCI lifecycle hooks are `gpu_i2c_probe()`, `gpu_i2c_remove()`, and `gpu_i2c_resume()`.

The adapter algorithm advertises I2C plus SMBus emulation, but the quirk table limits reads to four bytes and combined write-then-read second messages to four bytes because the controller sends STOP after reads.

## Control Flow
Probe enables the PCI device, sets bus mastering, maps BAR 0, allocates MSI vectors, programs pad control and 100 kHz timing, registers the adapter, then instantiates a CCGx UCSI client through `i2c_new_ccgx_ucsi()` with software-node properties for NVIDIA GPU firmware and device-scoped power supply behavior.

Transfers run under runtime PM. Writes explicitly send START, address byte, payload bytes, and then STOP. Reads program the target address register and use a controller read command with implicit START and generated NACK. `gpu_i2c_check_status()` polls the cycle trigger/status bits and maps controller status to Linux error codes. Resume re-enables the bus and requests runtime resume of the CCGx client to handle connector-change firmware behavior.

## Dependencies
The file depends on PCI, runtime PM, the I2C core, `i2c-ccgx-ucsi.h`, software nodes/properties, power supply scope constants, MMIO polling, and unaligned big-endian helpers for packing up to four read bytes.

## Integration Points
PCI matching uses NVIDIA vendor ID with class `PCI_CLASS_SERIAL_UNKNOWN` to avoid product-ID dependency. The driver registers a regular adapter named `NVIDIA GPU I2C adapter` and then binds the CCGx UCSI client on that adapter. Runtime PM autosuspend is set to three seconds after successful client creation.

## Risks
The PCI class-based match can bind broadly to future NVIDIA devices, relying on transfer failure if the hardware is unsuitable. The read limitation is architectural and enforced through adapter quirks; callers needing larger reads must be split by the I2C core. Error handling attempts STOP on failed writes, but a failed first START skips STOP. The source contains a duplicate unreachable `return status;`, which is harmless but signals dead code. Resume depends on reprogramming pad/timing registers before the UCSI client wakes.

## Test/Build Signals
Build requires PCI, PM, I2C, and CCGx UCSI support. Runtime validation is successful PCI probe, adapter registration, CCGx UCSI client creation, Type-C/UCSI traffic consisting of small read and write transactions, runtime suspend/resume, and no timeout/NO_ACK logs from `gpu_i2c_check_status()`.
