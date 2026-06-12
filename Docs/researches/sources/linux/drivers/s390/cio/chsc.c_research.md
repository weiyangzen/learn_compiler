# Research: sources/linux/drivers/s390/cio/chsc.c

## Purpose
Provides the in-kernel CHSC command layer for the s390 channel subsystem. It issues CHSC requests, converts CHSC response codes, gathers subchannel/channel-path characteristics, handles store-event-information CRWs, controls channel measurement setup, and exports helpers used by QDIO, SCM, PCI, and ccw paths.

## Important APIs/Data Structures
Key globals are `sei_page`, `chsc_page`, `chsc_page_lock`, `css_general_characteristics`, `css_chsc_characteristics`, and the `chsc_notifiers` blocking chain. Important APIs include `chsc_get_ssd_info()`, `chsc_ssqd()`, `chsc_sadc()`, `chsc_chp_online()`, `chsc_chp_offline()`, `chsc_chp_vary()`, `chsc_secm()`, `chsc_determine_channel_path_desc()`, `chsc_get_channel_measurement_chars()`, `chsc_enable_facility()`, `chsc_siosl()`, `chsc_scm_info()`, `chsc_pnso()`, `chsc_sgib()`, and `chsc_scud()`.

## Control Flow
`chsc_init()` allocates command pages and registers the CSS CRW handler. `chsc_process_crw()` issues Store Event Information and dispatches notification type 0/2 events. Type 0 events cover link incidents, resource accessibility, AP config, channel-path availability/configuration, SCM updates, and FCES. Channel-path online/offline/vary paths update descriptions, call subchannel staged iterators, and schedule reprobes as needed. Command helpers serialize shared-page users with `chsc_page_lock`.

## Dependencies
Depends on the low-level `chsc()` instruction wrapper, CRW handling, CSS slow-path scheduling, channel-path registration, CIO debug logging, s390 CHSC response layouts, PCI event hooks, SCM bus hooks, QDIO descriptors, DMA address conversion, and notifier chains.

## Integration Points
`css.c` calls initialization, characteristic detection, MSS enablement, CSS ID lookup, and SECM. `chp.c` uses channel-path description and measurement helpers. `device.c` uses `chsc_siosl()` for model-dependent logging. Other s390 drivers consume exported CHSC helpers for QDIO, PNSO, SGIB, SCM, and SCUD.

## Risks
Many commands share one page, so missing locking around `chsc_page` would corrupt requests. Event handling must tolerate firmware differences such as unsupported NTSM. Several paths treat CHSC condition code 3 as not-operational and other positive codes as busy; wrong mapping can trigger unnecessary reprobes or lost events. Optional facilities must be gated by CSS/CHSC characteristics.

## Test/Build Signals
Build with s390 CHSC/CIO support and consumers such as QDIO/SCM. Runtime signals include successful characteristic detection, CRW SEI processing, channel-path hotplug/vary behavior, CSS `cm_enable`, SIOSL logging, and no shared-page races under concurrent CHSC helper calls.
