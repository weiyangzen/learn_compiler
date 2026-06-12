# Research: sources/linux/drivers/i2c/busses/i2c-cht-wc.c

## Purpose
This file implements the Intel Cherry Trail Whiskey Cove PMIC external-charger I2C adapter. The adapter performs SMBus byte-data transactions through PMIC regmap registers and also provides an IRQ domain/chip for the charger client connected behind the adapter.

## Important APIs/Data Structures
- `struct cht_wc_i2c_adap` stores the adapter, wait queue, IRQ chip/domain, locks, regmap, optional charger client, client IRQ, IRQ masks, read data, and transfer completion/error flags.
- `cht_wc_i2c_adap_algo` exposes only `.smbus_xfer` and byte-data functionality.
- `cht_wc_i2c_adap_lock_ops` customizes I2C bus locking depth because this adapter is itself below an I2C-backed PMIC/MFD path.
- Static `i2c_board_info` and software-node/platform-data blocks describe known charger ICs for specific Whiskey Cove models.

## Control Flow
Probe gets the parent PMIC regmap and platform IRQ, initializes locks and IRQ chip state, clears/sets PMIC interrupt masks, creates a one-entry IRQ domain for the charger client, requests a threaded IRQ, registers the adapter, chooses board info from `pmic->cht_wc_model`, and instantiates the charger client if known. SMBus transfer writes target address, optional write data, command offset, and read/write control, then waits for adapter IRQ completion or manually invokes the thread handler after timeout to account for serialized GPIO IRQ delays. The threaded handler reads PMIC IRQ status and read data, acknowledges IRQs, wakes transfer waiters, and dispatches charger client IRQs with `generic_handle_irq_safe()`.

## Dependencies
The driver depends on Intel SoC PMIC MFD/regmap APIs, IRQ domain/chip APIs, wait queues, mutexes, ACPI/platform integration, charger platform data, regulators, and the I2C SMBus core.

## Integration Points
It binds to platform ID `cht_wcove_ext_chgr`. It creates downstream charger devices such as `bq24190`, `bq25890`, and `bq25892` for specific PMIC model IDs. The custom IRQ chip exposes PMIC client IRQ masking to those charger drivers.

## Risks
Only SMBus byte-data transfers are supported. The manual fallback call into the threaded handler is intentional but unusual and must preserve locking. Charger instantiation depends on model-specific board info; unknown models register only the adapter. Nested I2C locking is hardcoded to depth 1 and would be wrong for additional mux layers.

## Test/Build Signals
Test each known `cht_wc_model`, unknown model behavior, SMBus read/write success, NACK/error IRQ handling, 30 ms timeout fallback, charger client IRQ masking/unmasking, remove cleanup for client/adapter/domain, and lockdep behavior on parent-child I2C transfers.
