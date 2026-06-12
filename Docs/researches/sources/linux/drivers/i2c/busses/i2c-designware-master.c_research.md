# Research: sources/linux/drivers/i2c/busses/i2c-designware-master.c

## Purpose
This file implements master-mode transfer logic for Synopsys DesignWare I2C controllers. It calculates SCL timings, configures master functionality, drives interrupt or polling-based transfers, handles SMBus block reads, provides recovery setup, and includes a special AMD Navi GPU polling transfer quirk.

## Important APIs/Data Structures
The code uses `struct dw_i2c_dev` transfer fields: message array, write/read indices, TX/RX buffers, outstanding read count, completion, abort source, and status bits. Exported functions are `i2c_dw_isr_master()`, `i2c_dw_xfer()`, `i2c_dw_configure_master()`, and `i2c_dw_probe_master()`. `i2c_dw_init_recovery_info()` fills `struct i2c_bus_recovery_info` using optional SCL/SDA GPIOs and pinctrl.

## Control Flow
`i2c_dw_probe_master()` initializes completion, computes timing registers, preserves BIOS-advertised bus-clear support, and configures GPIO recovery. `i2c_dw_xfer()` selects AMD Navi quirk handling or the common transfer path. The common path gets runtime PM, acquires hardware lock, splits message arrays at `I2C_M_STOP`, validates that grouped messages share target-address constraints, and calls `__i2c_dw_xfer_one_part()`. That routine waits for idle bus, initializes target address and interrupts, waits for completion through IRQ or polling, disables the adapter, and converts abort/status state to errno. ISR handling reads/clears individual interrupt bits, pumps TX commands, drains RX FIFO, handles abort/STOP, and completes when all outstanding reads are done.

## Dependencies
It depends on common DesignWare helpers, regmap, runtime PM, reset, GPIO descriptors, pinctrl, and the Linux I2C/SMBus message model.

## Integration Points
Common `i2c_dw_probe()` calls `i2c_dw_probe_master()`, then adapter `.xfer` calls `i2c_dw_xfer()`. Common IRQ dispatch invokes `i2c_dw_isr_master()`. Recovery integrates with `i2c_generic_scl_recovery`. AMD Navi PCI front-end sets `MODEL_AMD_NAVI_GPU`, which redirects to `amd_i2c_dw_xfer_quirk()`.

## Risks
Transfer correctness depends on FIFO accounting and STOP/RESTART semantics. Some controllers cannot emit explicit restarts in same-direction grouped messages. SMBus block length handling can flood TX_EMPTY interrupts if not masked until length arrives. AMD Navi quirk uses a custom polling sequence and lacks protocol mangling support. Interrupt latency can cause early termination warnings.

## Test/Build Signals
Build requires the common DesignWare module. Runtime tests should include read/write, repeated start, `I2C_M_STOP` splitting, SMBus block reads, polling mode, TX abort/NACK/arbitration lost, GPIO bus recovery, suspend/resume, and AMD Navi-specific UCSI transactions when applicable.
