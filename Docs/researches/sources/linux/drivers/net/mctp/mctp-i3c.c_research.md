# Research: sources/linux/drivers/net/mctp/mctp-i3c.c

## Purpose
Implements the DSP0233 MCTP I3C transport. It creates an MCTP netdev for each I3C master bus marked as an MCTP controller and attaches MCTP-capable I3C endpoint devices to that bus.

## Important APIs/Data Structures
Main structures are `struct mctp_i3c_bus`, `struct mctp_i3c_device`, and internal synthetic MAC header `struct mctp_i3c_internal_hdr` containing 48-bit source/destination provisioned IDs. It uses `i3c_driver`, I3C bus notifiers, IBI setup, `i3c_device_do_xfers`, a TX kthread, and standard MCTP netdev registration.

## Control Flow
Module init registers the bus notifier, scans existing I3C buses, then registers an `i3c_driver` matching DCR `I3C_DCR_MCTP`. Bus add checks the master node for `mctp-controller`, allocates a netdev, stores the controller PID, and starts a TX thread. Device probe binds endpoints to an existing MCTP bus and enables In-Band Interrupts. RX is IBI-driven: the handler filters MDB `0xAE`, performs an I3C read, validates PEC, trims the PEC, and passes the packet to MCTP. TX queues one skb, looks up the destination PID, appends PEC, and writes with `I3C_SDR`.

## Dependencies
Requires I3C master/device APIs, IBI support, MCTP core, `i2c_smbus_pec` for PEC calculation, unaligned 48-bit helpers, and devicetree controller marking.

## Integration Points
The netdev uses `MCTP_PHYS_BINDING_I3C` and 48-bit link-layer addresses. I3C bus add/remove notifications control netdev lifetime; endpoint add/remove controls the per-device list used by transmit lookup.

## Risks
The driver only supports IBI mode, so polling-only controllers fail. Races between endpoint removal and queued TX are handled by per-device mutexes but remain important. Endpoint max write/read lengths constrain route MTUs, and mixed bus/device notifier ordering can remove objects before device remove callbacks.

## Test/Build Signals
Build should expose an `mctpi3c*` netdev only on buses with `mctp-controller`. Runtime checks should cover IBI reception, PEC failures, endpoint removal while TX is queued, oversized writes against `mwl`, and module unload after bus removal.
