# Research: sources/linux/drivers/usb/musb/musb_debugfs.c

## Purpose
This file implements MUSB debugfs support. It exposes register dumps, USB test mode control, and host soft-connect control for an initialized MUSB controller.

## Important APIs and Data Structures
`struct musb_register_map` describes register name, offset, and access width for `regdump`. File operations are created for `regdump`, `testmode`, and `softconnect`. Public lifecycle functions are `musb_init_debugfs()` and `musb_exit_debugfs()`.

## Control Flow
`musb_init_debugfs()` creates a per-controller directory under `usb_debug_root` and three files. `regdump` resumes the controller, iterates `musb_regmap`, reads each register at the declared width, and autosuspends again. `testmode` reads or writes `MUSB_TESTMODE`; writing rejects changes if a test mode is already active and can load the USB high-speed test packet before setting `MUSB_TEST_PACKET`. `softconnect` reports or toggles host session state for selected OTG states by manipulating `MUSB_DEVCTL_SESSION` and root disconnect behavior.

## Dependencies
The file depends on debugfs, seq_file, user-copy helpers, runtime PM, MUSB core/register APIs, and helper functions such as `musb_load_testpacket()`, `musb_root_disconnect()`, and `musb_get_state()`.

## Integration Points
`musb_core.c` calls the init and exit helpers during controller lifecycle. The debugfs nodes inspect and mutate live controller registers, making them operational diagnostics and compliance-test hooks rather than passive metadata.

## Risks
Register dumping and writes require runtime PM references; missing error handling around `pm_runtime_get_sync()` could read while a device is not fully available. `testmode` accepts prefix strings and writes a zero test value for unrecognized input, so user input should be controlled. `softconnect` only acts in specific host states and can alter session context saved for runtime resume.

## Test and Build Signals
Build signals include `CONFIG_DEBUG_FS` adding `musb_debugfs.o`. Runtime signals include debugfs directory creation, readable `regdump`, correct string output and one-shot behavior for `testmode`, successful test packet loading, and host softconnect toggling session state without breaking runtime PM.
