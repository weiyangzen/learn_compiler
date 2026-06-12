# Research: sources/linux/drivers/net/ipa/ipa.h

## Purpose

This header defines the central `struct ipa` object shared across the IPA driver and declares `ipa_setup()`, the setup-stage entry point used once GSI hardware is ready. It is the aggregation point for IPA hardware state, memory, endpoints, power, interrupts, modem state, QMI, and the embedded GSI subsystem.

## Important APIs/Data Structures

- `struct ipa` embeds `struct gsi` as its first major subsystem and stores the selected `enum ipa_version` and device pointer.
- Setup synchronization uses `struct completion completion`, which is also used by pipeline clear command flow.
- Power, interrupt, SMP2P, remoteproc notifier, microcontroller, and QMI pointers/fields connect IPA to surrounding kernel subsystems.
- Table state includes `table_addr`, `table_virt`, `route_count`, `modem_route_count`, and `filter_count`.
- Register and memory state includes `reg_virt`, `regs`, IPA-local memory DMA/virtual addresses, IMEM/SMEM IOVAs and sizes, zero buffer storage, and an array of `struct ipa_mem` descriptors.
- Endpoint state includes dynamic bitmaps for defined/available/setup/enabled endpoints, a `filtered` bitmap, modem TX count, endpoint array, GSI channel-to-endpoint map, and endpoint-name map.
- Modem integration includes `setup_complete`, atomic `modem_state`, `modem_netdev`, and embedded `struct ipa_qmi`.
- `int ipa_setup(struct ipa *ipa)` starts the setup stage after firmware/GSI readiness.

## Control Flow

The header describes the staged IPA lifecycle. Early init can allocate software structures without touching hardware, config requires IPA power and register access, and setup runs only after GSI firmware is ready. `ipa_setup()` is the transition into that final stage, allowing immediate commands over the AP command endpoint to initialize tables, headers, resources, and other hardware state.

## Dependencies

The header includes Linux notifier/types plus IPA subsystem headers for GSI, endpoint, memory, QMI, and version definitions. It forward-declares network device and internal IPA subsystem types to avoid pulling in every implementation header.

## Integration Points

Nearly every IPA module receives or derives a `struct ipa *` and reads fields defined here. `gsi.c` operates on `ipa->gsi`, command code uses `ipa->completion` and endpoint maps, memory/table code uses memory and table fields, endpoint code manages endpoint bitmaps and maps, modem/QMI code uses modem fields, and power/interrupt code attaches through the stored subsystem pointers.

## Risks

This structure has broad ownership boundaries; changing field semantics can silently break multiple modules. Bitmaps and endpoint arrays must stay consistent with `endpoint_count`, available hardware, and platform data. Table and memory addresses are used in DMA/immediate commands, so stale offsets or sizes can corrupt hardware state. Setup-stage fields such as `setup_complete`, `uc_loaded`, and modem state are synchronization-sensitive.

## Test/Build Signals

Build signal is successful compilation of all IPA modules that include this header. Runtime validation includes successful staged init/config/setup, endpoint map creation, command pipeline clear completion through `ipa->completion`, modem network-device registration, QMI startup, and clean teardown without leaked power, interrupt, or memory resources.
