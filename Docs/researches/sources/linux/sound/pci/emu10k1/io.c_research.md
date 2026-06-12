# Research: sources/linux/sound/pci/emu10k1/io.c

## Purpose
`io.c` provides low-level register, SPI, I2C, FPGA, and interrupt-enable helpers for EMU10K1-family hardware. It is the common access layer used by PCM, mixer, proc, timer, P16V, and initialization code to serialize reads and writes to the chip's I/O port register windows.

## Important APIs and Data Structures
- Exported pointer-register helpers: `snd_emu10k1_ptr_read()`, `snd_emu10k1_ptr_write()`, and `snd_emu10k1_ptr_write_multiple()`.
- Second register-window helpers: `snd_emu10k1_ptr20_read()` and `snd_emu10k1_ptr20_write()`.
- Serial control helpers: `snd_emu10k1_spi_write()` and `snd_emu10k1_i2c_write()`.
- EMU1010 FPGA helpers: `snd_emu1010_fpga_write()`, `snd_emu1010_fpga_write_lock()`, `snd_emu1010_fpga_read()`, `snd_emu1010_fpga_link_dst_src_write()`, `snd_emu1010_fpga_link_dst_src_read()`, `snd_emu1010_get_raw_rate()`, `snd_emu1010_update_clock()`, and `snd_emu1010_load_firmware_entry()`.
- Interrupt helpers include `snd_emu10k1_intr_enable()`, `snd_emu10k1_intr_disable()`, and voice loop/half-loop interrupt enable, disable, and acknowledge functions.

## Control Flow
Pointer-register operations combine a register number and channel into the chip's PTR/PTR2 selector, write that selector to the I/O port, then read or write DATA/DATA2. Encoded bitfield registers are handled by masking and shifting after a full register read; writes validate that the supplied value fits the encoded field.

`snd_emu10k1_ptr_write_multiple()` batches raw register writes under one `emu_lock` hold and terminates on `REGLIST_END`. The SPI writer serializes through `spi_lock`, targets the P17V SPI register on CA0108 hardware, toggles control bits around a 16-bit data word, and polls for completion. The I2C writer serializes through `i2c_lock`, writes ADC register/data payload to `P17V_I2C_1`, starts a transaction through `P17V_I2C_ADDR`, retries aborts, and returns errors on invalid arguments or repeated failure.

EMU1010 FPGA access uses the GPIO register as a bit-serial control/data interface. Locked write/read helpers clock register and value phases through `A_GPIO`; link helpers write HANA destination/source selectors; rate helpers read HANA word-clock counters and round external rates to 44.1 or 48 kHz classes for `emu->emu1010.word_clock` and dock LEDs. Firmware loading bit-bangs reset, clock, and data lines from a firmware blob.

Interrupt helpers update the global `INTE` register or voice loop/half-loop mask registers under `emu_lock`. Acknowledge helpers write the relevant bit to CLIP/HLIP registers.

## Dependencies
This file depends on Linux I/O port primitives, delays, firmware buffers, spinlocks/mutex assertions, and register definitions from `<sound/emu10k1.h>` plus P17V I2C/SPI definitions from `p17v.h`. It assumes `struct snd_emu10k1` contains port base, capability flags, locks, FPGA state, and current word-clock state.

## Integration Points
Most other EMU10K1 files call these helpers rather than touching PTR/DATA directly. IRQ setup and teardown use the interrupt helpers; P16V and ADC initialization use PTR2, I2C, and SPI helpers; proc diagnostics use PTR/PTR2 and FPGA reads; EMU1010 initialization and clock routing use the HANA link helpers.

## Risks
Invalid register encoding can select the wrong hardware channel, so `check_ptr_reg()` and `snd_BUG_ON()` checks are important. SPI/I2C/FPGA access is timing-sensitive and uses busy waits; incorrect delays or missing serialization can cause failed transactions or interrupt floods. FPGA reads can trigger GPIO interrupts because they manipulate shared GPIO input pins. Firmware upload bit order and reset sequencing are hardware-specific and fragile.

## Test and Build Signals
Build coverage comes from compiling the EMU10K1 driver with CA0108/P16V and EMU1010 support paths. Runtime signals include successful ADC I2C writes, P17V SPI writes, stable EMU1010 clock reporting, and absence of timeout warnings such as `emu10k1:I2C:timeout` or `Writing to ADC failed!`. Proc register reads and active PCM playback/capture indirectly exercise PTR/PTR2 locking and interrupt mask helpers.
