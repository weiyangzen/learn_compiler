# Research: sources/linux/drivers/iio/adc/berlin2-adc.c

## Purpose

This file implements the Marvell Berlin2 ADC and temperature sensor IIO driver. It exposes voltage channels 0-5 and 7 as raw ADC values and channel 6 as a processed temperature sensor reading. Conversions are interrupt-driven through a syscon regmap.

## Important APIs/Data Structures

`struct berlin2_adc_priv` stores the parent syscon regmap, a mutex, waitqueue, `data_available` flag, and last data value. `berlin2_adc_channels` defines voltage channels, one temperature channel, and a software timestamp channel. The IIO callback is `berlin2_adc_read_raw`.

The driver binds to `marvell,berlin2-adc`. It obtains two named IRQs, `adc` and `tsen`, and a syscon regmap from the parent OF node.

## Control Flow

Probe allocates an IIO device, gets the parent syscon regmap, requests ADC and temperature-sensor IRQs, initializes waitqueue and mutex, powers up the ADC through `BERLIN2_SM_CTRL_ADC_POWER`, registers a devm cleanup action to power it down, and registers the IIO device.

Voltage reads enable the selected ADC interrupt, program the ADC select and start bits, wait up to 1000 ms for the IRQ to set `data_available`, disable the interrupt, clear ADC start, copy `priv->data`, clear `data_available`, and unlock. The ADC IRQ reads `BERLIN2_SM_ADC_DATA`, masks it to 10 bits, clears ready bits, and wakes the waitqueue.

Temperature reads similarly enable TSEN interrupt, configure ADC rotation and TSEN trim/settling/start, wait for the TSEN IRQ, clear TSEN start, sign-adjust the raw 12-bit-style value when above 2047, and convert it to milli-Celsius with the in-driver formula.

## Dependencies

The driver depends on platform/OF probing, parent syscon/regmap access, named IRQs, waitqueues, mutexes, and IIO core. It uses `devm_add_action_or_reset` to ensure ADC powerdown on probe failure or remove.

## Integration Points

The ADC and temperature sensor are exposed as one IIO device. Consumers/userspace see raw voltage channels and a processed temperature channel. The syscon parent supplies register access instead of a dedicated MMIO mapping in this driver.

## Risks

`data_available` and `data` are shared by ADC and TSEN read paths, but the common mutex serializes reads. If future code adds buffered or concurrent reads, it must preserve that serialization or split state by conversion type. The temperature conversion formula and hardcoded trim value are driver-local hardware assumptions.

The IRQ handlers always return `IRQ_HANDLED`, even if no ready bit was set, which is acceptable for dedicated IRQs but would be questionable if IRQ sharing were introduced.

## Test/Build Signals

Build coverage needs syscon/regmap and IIO. Runtime checks should verify both named IRQs are present, ADC power bit is set during probe and cleared on cleanup, raw reads complete through the ADC IRQ, temperature reads complete through the TSEN IRQ, and timeout paths return `-ETIMEDOUT` if no interrupt arrives.
