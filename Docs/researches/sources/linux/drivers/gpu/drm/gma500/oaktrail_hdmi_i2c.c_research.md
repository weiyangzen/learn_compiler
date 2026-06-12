# Research: sources/linux/drivers/gpu/drm/gma500/oaktrail_hdmi_i2c.c

## Purpose
Provides the Oaktrail HDMI controller's dedicated I2C adapter for EDID reads through HDMI hardware registers and interrupts.

## Important APIs/Data Structures
Public APIs are `oaktrail_hdmi_i2c_init()` and `oaktrail_hdmi_i2c_exit()`. Private `struct hdmi_i2c_dev` stores the adapter pointer, mutex, completion, transaction status, active message, and buffer offset. A static numbered adapter named `oaktrail_hdmi_i2c` uses bus number 3.

## Control Flow
Init allocates state, binds it to `oaktrail_hdmi_dev`, configures GPIO pins 52/53 for HDMI I2C, requests a shared IRQ, and registers the numbered adapter. Transfers lock the I2C mutex, enable the HDMI I2C unit and interrupts, process read/write messages, then disable interrupts. Reads start an EDID transaction and wait for IRQ completions; the handler drains 64-byte chunks and marks transaction done.

## Dependencies
Depends on PCI IRQs, Linux I2C core, completions, mutexes, HDMI MMIO in `oaktrail_hdmi_dev`, and GPIO MMIO remapping.

## Integration Points
Initialized by `oaktrail_hdmi_setup()` and torn down by `oaktrail_hdmi_teardown()`. Intended for HDMI EDID access; `oaktrail_hdmi.c` currently still uses a raw EDID fallback.

## Risks
The wait loop ignores timeout return values and can spin repeatedly if status never advances. `hdmi_i2c_read()` copies fixed 64-byte chunks without checking message length. Static bus number 3 can conflict with other adapters.

## Test/Build Signals
Signals are successful IRQ request, `i2c_add_numbered_adapter()` success, completed EDID reads, and clean IRQ/adapter removal at teardown.
