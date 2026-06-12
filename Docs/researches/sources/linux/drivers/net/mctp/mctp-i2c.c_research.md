# Research: sources/linux/drivers/net/mctp/mctp-i2c.c

## Purpose
Implements the DSP0237 MCTP SMBus/I2C transport as Linux MCTP net devices. It creates one `ARPHRD_MCTP` netdev per participating I2C adapter, while sharing a single root-adapter `i2c_client` across mux child adapters.

## Important APIs/Data Structures
Key structures are `struct mctp_i2c_client`, `struct mctp_i2c_dev`, and on-wire `struct mctp_i2c_hdr`. It registers an `i2c_driver`, an I2C bus notifier, `net_device_ops`, `header_ops`, and `mctp_netdev_ops.release_flow`. TX uses a kthread, `sk_buff_head`, an unlock marker skb, and MCTP flow state stored in `mctp_sk_key.dev_flow_state`.

## Control Flow
Module init registers the I2C driver and bus notifier. Probe creates the root slave client, registers `mctp_i2c_slave_cb`, scans existing adapters, and creates netdevs for adapters marked `mctp-controller`. RX accumulates bytes in the I2C slave callback, validates command, length, and PEC at STOP, then injects an skb through `netif_rx`. TX builds an SMBus/I2C header, queues skb work, calculates PEC, locks the I2C segment when a request flow needs response affinity, and releases that lock on MCTP flow release.

## Dependencies
Depends on the kernel I2C slave API, optional I2C mux support, MCTP core/netdev registration, `i2c_smbus_pec`, kthreads, netdevice stats, and devicetree property `mctp-controller`.

## Integration Points
Integrates with MCTP routing through `mctp_register_netdev(..., MCTP_PHYS_BINDING_SMBUS)`, with I2C enumeration through `bus_register_notifier`, and with mux topology through `i2c_root_adapter`.

## Risks
The correctness-sensitive areas are mux root matching, selected-device lifetime handling with `dev_hold/dev_put`, bus-lock reference counting, PEC validation, RX during unregister, and queue wake/stop behavior. Incorrect flow release can leave the I2C segment locked.

## Test/Build Signals
Builds as the MCTP I2C transport module. Useful signals are successful module load, netdev creation for root and mux adapters, MCTP packet RX/TX with valid PEC, adapter hotplug add/remove, and unregister without stuck I2C locks or netdev references.
