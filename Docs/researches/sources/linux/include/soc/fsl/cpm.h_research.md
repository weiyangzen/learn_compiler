# Research: sources/linux/include/soc/fsl/cpm.h

## Purpose
Defines common Freescale Communication Processor Module (CPM) and QUICC Engine parameter RAM structures, command opcodes, function-code bits, and buffer descriptor status flags. It also declares CPM command and GPIO helper APIs.

## Important APIs/Data Structures
Important structures include `spi_pram`, `usb_ctlr`, and `cpm_buf_desc`/`cbd_t`. Macros define CPM function code flags, command opcodes, serial/Ethernet/transparent/I2C buffer descriptor bits, and CPM1-specific flag differences. Public functions are `cpm_command()` when `CONFIG_CPM` is enabled, a stub returning `-ENOSYS` otherwise, and `cpm2_gpiochip_add32()`.

## Control Flow
Protocol drivers allocate parameter RAM, initialize protocol-specific PRAM structures and buffer descriptor rings, issue CPM commands such as init, stop, restart, hunt mode, close RX BD, or set address, and then drive Tx/Rx through BD status ownership bits. GPIO support registers 32-bit CPM2 GPIO chips.

## Dependencies
Includes Linux compiler/types/errno/of headers and `<soc/fsl/qe/qe.h>`. The inclusion relationship is mutual in places because CPM and QE share PRAM and BD concepts.

## Integration Points
Used by legacy PowerPC CPM and QE serial, Ethernet, SPI, USB, and I2C drivers. It provides common definitions where CPM and QUICC Engine hardware programming models overlap.

## Risks
BD status bit names overlap across protocols and directions, so using a macro in the wrong context can mis-handle ownership or errors. CPM1 lacks some function-code flags that are zeroed by config guards. Command stubs return `-ENOSYS` when CPM is disabled and must be handled by generic users.

## Test/Build Signals
Build signals include CPM/QE protocol drivers compiling with and without `CONFIG_CPM`. Runtime signals include successful CPM command completion, correct BD ring wrap/ready/empty transitions, Ethernet error-stat decoding, and GPIO chip registration on CPM2 hardware.
