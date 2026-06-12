# Research: sources/linux/include/uapi/linux/dvb/frontend.h

## Purpose
This header defines the DVB frontend userspace API for tuner discovery, tuning, delivery-system configuration, DiSEqC/LNB control, frontend status, and DVBv5 property-based operation.

## Important APIs/data structures
`struct dvb_frontend_info` reports legacy frontend identity, frequency and symbol rate ranges, and `enum fe_caps` capabilities. Tuning and control enums cover frontend type, status bits, spectral inversion, code rates, modulation, transmission mode, guard interval, hierarchy, interleaving, pilot, rolloff, and delivery systems.

The DVBv5 property API uses `struct dtv_property` and `struct dtv_properties`, with command IDs from `DTV_UNDEFINED` through `DTV_SCRAMBLING_SEQUENCE_INDEX`. Statistics use `struct dtv_stats` and `struct dtv_fe_stats` with scale types for not available, decibel, relative, or counter data. DiSEqC structs carry master commands and slave replies. Ioctls include `FE_GET_INFO`, DiSEqC operations, tone and voltage control, status and signal reads, event retrieval, tuning mode, Dish Network legacy command, and `FE_SET_PROPERTY`/`FE_GET_PROPERTY`.

## Control flow
Applications query frontend info and supported delivery systems, construct a sequence of DVBv5 properties such as delivery system, frequency, modulation, symbol rate, FEC, bandwidth, stream ID, and LNA, then call `FE_SET_PROPERTY` and tune. Status is polled with `FE_READ_STATUS` or events, and quality metrics are read through property statistics. Satellite control may set voltage, tone, and DiSEqC messages before tuning.

## Dependencies
The header includes `linux/types.h` and `<time.h>` outside the kernel. It is part of the broader DVB UAPI and is normally used with demux, CA, audio, video, and net headers.

## Integration points
It integrates with `/dev/dvb/adapter*/frontend*`, demux PID filtering, DVR capture, DVB scanning tools, and satellite LNB or switch hardware. DVBv3 compatibility definitions are preserved, but modern applications are expected to use the DVBv5 property API.

## Risks
Legacy DVBv3 ioctls are deprecated and cannot represent many second-generation or multi-delivery-system frontends. Some units differ by delivery system, such as satellite frequencies in kHz versus terrestrial/cable frequencies in Hz. Pointer-bearing structures such as `dtv_properties` and packed property unions require careful 32-bit and 64-bit compatibility handling.

## Test/build signals
Build tests should compile both DVBv5 property users and legacy typedef users. Runtime tests should query `FE_GET_INFO`, enumerate `DTV_ENUM_DELSYS`, issue a property set/get round trip, read `FE_READ_STATUS`, and validate statistic scale handling for unavailable metrics.
