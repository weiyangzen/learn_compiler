# Research: sources/linux/drivers/s390/crypto/ap_card.c

## Purpose
`ap_card.c` implements AP card device creation and card-level sysfs attributes for the AP bus.

## Important APIs/Data Structures
The key exported constructor is `ap_card_create()`, which allocates and initializes `struct ap_card`. Sysfs attributes expose hardware type, raw type, queue depth, AP function bits, aggregate request counts, request/pending queue counts, modalias, configured state, checkstop state, and max message size.

## Control Flow
`ap_card_create()` fills the embedded AP device release/type metadata, compatible device type, raw TAPQ hardware info, card ID, and max message size derived from the TAPQ message-length field. Sysfs store handlers reset aggregate request counters or call `sclp_ap_configure()`/`sclp_ap_deconfigure()` to change card configuration, then emit configuration uevents.

## Dependencies
The file depends on AP bus structures, AP queue hash/lock, SCLP AP configure/deconfigure calls, and TAPQ hardware info fields.

## Integration Points
`ap_bus.c` calls `ap_card_create()` during adapter scans and attaches the resulting device to `/sys/devices/ap` under the AP bus. Queue count attributes aggregate over `ap_queues`, linking card state to child queues.

## Risks
Request counter aggregation walks the global AP queue hash and requires `ap_queues_lock`. Configuration sysfs writes update the local `ac->config` state after SCLP success; scan code also updates this state based on hardware configuration changes.

## Test/Build Signals
Signals include creation of `ap_card` devices named `card%02x`, readable card attributes, resettable request counts, successful configure/deconfigure sysfs writes, and correct `max_msg_size` propagation into `ap_max_msg_size` from bus scanning.
