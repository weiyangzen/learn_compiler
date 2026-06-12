# Research: sources/linux/drivers/comedi/drivers/vmk80xx.c

## Purpose
This file implements the Comedi USB driver for Velleman K8055/VM110 and K8061/VM140 boards. It provides instruction-based analog input/output, digital input/output, counters, and PWM access across two related but protocol-distinct board families.

## Important APIs/data structures
- `struct vmk80xx_board` describes per-model capabilities such as channel counts, maxdata, range tables, and optional PWM support.
- `vmk80xx_boardinfo[]` is the device capability table keyed by USB ID metadata.
- `struct vmk80xx_private` stores discovered endpoints, a semaphore used as a concurrency limiter, USB RX/TX buffers, and the active model.
- Transport helpers: `vmk80xx_do_bulk_msg()`, `vmk80xx_read_packet()`, `vmk80xx_write_packet()`, `vmk80xx_reset_device()`.
- Per-subdevice handlers: `vmk80xx_ai_insn_read()`, `vmk80xx_ao_insn_write()`, `vmk80xx_ao_insn_read()`, `vmk80xx_di_insn_bits()`, `vmk80xx_do_insn_bits()`, `vmk80xx_cnt_insn_read()`, `vmk80xx_cnt_insn_config()`, `vmk80xx_cnt_insn_write()`, `vmk80xx_pwm_insn_read()`, `vmk80xx_pwm_insn_write()`.
- Attachment helpers: `vmk80xx_find_usb_endpoints()`, `vmk80xx_alloc_usb_buffers()`, `vmk80xx_init_subdevices()`, `vmk80xx_auto_attach()`, `vmk80xx_detach()`.

## Control flow
`vmk80xx_usb_probe()` passes the matched `driver_info` index into `comedi_usb_auto_config()`, which reaches `vmk80xx_auto_attach()`. Auto-attach resolves the board descriptor, allocates private state, discovers endpoints with direction rules that differ between K8055 and K8061, allocates packet buffers, optionally resets K8055 outputs, and then allocates/initializes Comedi subdevices based on the model. Runtime access is instruction-driven rather than streaming: each insn handler acquires `limit_sem`, formats the correct command/register layout for the active model, performs an interrupt or bulk transaction, extracts fields from the RX packet, and returns the number of successful samples/operations.

## Dependencies
- Comedi core for subdevice registration and digital state helpers.
- Linux USB APIs for interrupt messages, bulk messages, endpoint discovery, and USB-ID matching.
- Kernel math/utilities such as `int_sqrt()` for K8055 debounce-time conversion.
- Standard range tables such as `range_unipolar5`, `range_digital`, and the file-local `vmk8061_range`.

## Integration points
- The file integrates two USB protocol variants behind one Comedi driver, switching behavior on `devpriv->model`.
- Exposes 5 subdevices for K8055-class boards and 6 for K8061-class boards.
- Binds a large set of USB IDs for both families through `vmk80xx_usb_id_table`.
- Uses `usb_set_intfdata()` but otherwise keeps all state local to this translation unit.

## Risks
- The driver relies on model-specific byte offsets and command semantics; the same helper often has split logic for K8055 versus K8061, making regressions easy when changing shared code.
- Error handling is “best effort” in some insn loops: handlers break on failed transfer and return the number of completed operations, which is correct for Comedi semantics but can hide partial-device failures if callers do not inspect counts carefully.
- Endpoint discovery assumes a particular endpoint topology for each model family. Unexpected firmware or clone devices could match USB IDs but expose incompatible endpoint layouts.
- The semaphore limits concurrency, but the code still shares RX/TX buffers across all instructions, so any future async extension would need a different ownership model.

## Test/build signals
- Build signals: `MODULE_DEVICE_TABLE(usb, vmk80xx_usb_id_table)` and `module_comedi_usb_driver(...)`.
- Runtime positive signals: successful endpoint discovery, optional K8055 reset, and subdevice allocation.
- Runtime failure signals: attach returns errors on missing endpoints, bad endpoint packet sizes, or buffer-allocation failures; individual insn handlers return short counts on transfer errors.
