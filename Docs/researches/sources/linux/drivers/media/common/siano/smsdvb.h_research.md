# Research: sources/linux/drivers/media/common/siano/smsdvb.h

## Purpose
`smsdvb.h` defines the shared DVB-facing state and debugfs hooks for the Siano DVB adaptation layer. It lets `smsdvb-main.c` and `smsdvb-debugfs.c` share client layout, statistics callback types, and the per-slice reception statistics structure.

## Important APIs/Data Structures
`struct smsdvb_client_t` contains list linkage, `smscore_device_t`, `smscore_client_t`, DVB adapter/demux/dmxdev/frontend objects, frontend status, tune/statistics completions, legacy BER/PER counters, board-event state, stat throttle timestamp, feed/tune flags, debugfs dentry/data, and printer function pointers. `struct RECEPTION_STATISTICS_PER_SLICES_S` represents a merged firmware statistics layout used for per-slice/per indication updates. The header declares debugfs lifecycle functions or no-op inline stubs depending on `CONFIG_SMS_SIANO_DEBUGFS`.

## Control Flow
The header supports a two-file flow: `smsdvb-main.c` allocates and owns `smsdvb_client_t`, while `smsdvb-debugfs.c` attaches optional debugfs data and printer callbacks. Firmware responses update the client and may call the installed printer callbacks. Client cleanup calls `smsdvb_debugfs_release()` before unregistering DVB and core objects.

## Dependencies
The header assumes included DVB, list, completion, and Siano core/statistics definitions from its includers. It references `struct sms_stats`, `struct sms_isdbt_stats`, and `struct sms_isdbt_stats_ex` from `smscoreapi.h`, plus debugfs `struct dentry` and DVB objects through the compilation units that include it.

## Integration Points
`smsdvb_client_t` is the integration object across Siano core client callbacks, Linux DVB frontend/demux registration, board event handling, and optional debugfs. The debugfs stubs allow `smsdvb-main.c` to call lifecycle functions unconditionally while keeping the feature optional at build time.

## Risks
Because the header lacks its own include guard and relies on includer context, accidental multiple inclusion or missing type includes could be fragile. The per-slice struct is documented as inferred from original code, so firmware ABI drift could silently corrupt statistics interpretation. Storing debugfs function pointers in the main client requires cleanup to null them before freeing debug data.

## Test/Build Signals
Build signals include successful compilation with debugfs enabled and disabled, proving the real declarations and stubs both match callers. Runtime signals include client fields being initialized before use, completions completing tune/stat waits, debugfs callbacks only firing while debug data exists, and per-slice statistics updating frontend counters as expected.
