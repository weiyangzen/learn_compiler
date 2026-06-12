# Research: sources/linux/drivers/net/wireless/ath/carl9170/usb.c

## Purpose
`usb.c` is the carl9170 USB frontend. It owns USB device matching, probe/disconnect, firmware loading, URB pools, RX/TX/cmd endpoint submission, tasklet processing, restart/reset handling, suspend/resume, and registration with the rest of the carl9170/mac80211 driver.

## Important APIs and Data Structures
Main entry points are the USB driver callbacks `carl9170_usb_probe()`, `carl9170_usb_disconnect()`, optional PM callbacks, and runtime APIs `carl9170_usb_open()`, `carl9170_usb_stop()`, `carl9170_usb_restart()`, `carl9170_usb_reset()`, `carl9170_usb_tx()`, `carl9170_exec_cmd()`, and `__carl9170_exec_cmd()`. Important state includes `struct ar9170`, USB anchors (`rx_anch`, `rx_pool`, `rx_work`, `tx_wait`, `tx_anch`, `tx_cmd`, `tx_err`), URB counters, completions for command and firmware boot/load, and endpoint mode `usb_ep_cmd_is_bulk`.

## Control Flow
Probe resets the USB device, allocates `struct ar9170`, validates endpoints, initializes anchors/completions/tasklet/counters, stores interface data, and requests firmware asynchronously. Firmware completion parses firmware metadata, initializes RX interrupt and bulk URBs, opens the transport, uploads firmware by control transfers, waits for boot, echo-tests the command path, registers the hardware, then stops it until mac80211 opens it.

RX bulk completions move URBs to `rx_work`, replenish active URBs, and schedule a high-priority tasklet. The tasklet processes RX buffers through `carl9170_rx()`, returns URBs to the pool, submits more RX URBs, and runs the TX scheduler. TX data uses anchored bulk URBs from `tx_wait` to `tx_anch`; completion calls `carl9170_tx_callback()` or defers errors to `tx_err`. Commands are serialized by `tx_cmd_urbs`, wait for command responses via `cmd_wait` unless asynchronous, and restart on timeout.

## Dependencies
The file depends on Linux USB core, firmware loader, tasklets, mac80211, and carl9170-local headers `carl9170.h`, `cmd.h`, `hw.h`, and `fwcmd.h`. It calls `carl9170_rx()`, `carl9170_tx_scheduler()`, `carl9170_tx_callback()`, `carl9170_tx_drop()`, `carl9170_parse_firmware()`, `carl9170_register()`, `carl9170_unregister()`, `carl9170_reboot()`, `carl9170_echo_test()`, and state helpers/macros.

## Integration Points
This file connects the kernel USB driver model to carl9170 core registration and to mac80211 operation. It supplies the command execution service used by higher-level carl9170 code, hands RX data to `rx.c`, accepts TX SKBs from `tx.c`, and controls recovery paths that affect all driver state.

## Risks
URB anchor ownership and atomic counters must stay balanced across normal completion, error, disconnect, stop, restart, and suspend. Command serialization assumes one in-flight command URB; invalid response lengths intentionally do not complete and force timeout recovery. Firmware load/restart timing depends on boot completion and sleeps. This snapshot includes apparent duplicate statements such as repeated `return err;` and repeated `if (err)`, which are build/test signals.

## Test and Build Signals
Build with `CONFIG_CARL9170` and USB enabled. Runtime signals include successful endpoint validation, firmware request and boot completion, echo test success, RX URB pool replenishment, TX URB completion without leaks, command timeout recovery, disconnect cleanup without use-after-free, and suspend/resume reinitialization. Anchor emptiness and counter balance are especially important during stress tests.
