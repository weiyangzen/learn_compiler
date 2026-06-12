# Research: sources/linux/drivers/media/common/siano/smscoreapi.h

## Purpose
`smscoreapi.h` is the central public contract for the Siano MDTV core. It defines firmware names, device families and modes, protocol message ids, message header/data layouts, statistics structures, GPIO configuration, callback typedefs, core/client/device objects, and exported function prototypes used by transport drivers and DVB/IR layers.

## Important APIs/Data Structures
Important public structures are `smscore_device_t`, `smscore_buffer_t`, `smsdevice_params_t`, `smsclient_params_t`, `sms_msg_hdr`, `sms_msg_data*`, `sms_data_download`, `sms_version_res`, DVB/ISDB statistics structs, `sms_tx_stats`, `sms_rx_stats`, `sms_stats_dvb`, `sms_srvm_signal_status`, and `smscore_config_gpio`. Important enums include `sms_device_type_st`, `sms_power_mode_st`, `sms_bandwidth_mode`, `msg_types`, `SMS_DVB3_EVENTS`, and `SMS_DEVICE_MODE`. The public APIs cover device registration/start/unregister, hotplug registration, client registration, request sending, response dispatch, buffer management, GPIO, board id, and LED state.

## Control Flow
The header does not execute code, but it encodes the expected control flow. A transport fills `smsdevice_params_t` with callbacks and registers a core device. Hotplug consumers receive `smscore_device_t`, register clients using `smsclient_params_t`, send `sms_msg_hdr`-based requests, and receive `smscore_buffer_t` responses. Buffers move from the core pool to the transport, into client callbacks, then back through `smscore_putbuffer()`.

## Dependencies
The header depends on Linux device, list, mm, scatterlist, mutex, wait, timer, media-controller, and page headers. It includes `smsir.h` because `smscore_device_t` embeds `struct ir_t`. It exposes protocol-level values consumed by `smscoreapi.c`, `smsdvb-main.c`, `smsdvb-debugfs.c`, `smsendian.c`, and bus/board modules outside this work item.

## Integration Points
The firmware-name macros must match module firmware declarations and card-selection logic. `smscore_device_t` is the shared object passed between transport, core, board, IR, and DVB layers. The message ids provide the stable routing key for `smscore_onresponse()` and `smsdvb_onresponse()`. Statistics structs are consumed by DVB frontend cache updates and debugfs printers.

## Risks
Because this header mirrors firmware protocol ABI, field order, width, and signedness are high risk. The exported `smscore_device_t` exposes many internals, increasing coupling across modules. Some macros contain legacy naming/spelling, and protocol ids span a large range, so additions must avoid collisions. The header assumes callers respect DMA alignment and message length invariants.

## Test/Build Signals
Build signals include all Siano modules compiling against the same protocol definitions, no duplicate enum values introduced accidentally, and firmware macros staying synchronized with `MODULE_FIRMWARE()` entries. Runtime signals are successful mode detection, response routing by message id, correct DVB statistics interpretation, and correct GPIO/IR completion handling.
