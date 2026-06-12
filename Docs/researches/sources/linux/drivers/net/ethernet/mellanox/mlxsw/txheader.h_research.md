# Research: sources/linux/drivers/net/ethernet/mellanox/mlxsw/txheader.h

## Purpose
This header defines the mlxsw transmit header layout used when packets are injected from the host CPU into the switch. It provides bitfield accessors, constants, and enum values for packet control/data transmission metadata.

## Important APIs/Data Structures
The `MLXSW_ITEM32(tx, hdr, ...)` definitions describe fields in a 16-byte transmit header: version, control/data type, Ethernet protocol, router-origin marker, FID validity, switch partition ID, control TClass flag, destination port or multicast ID, FID, and packet type. Constants include `MLXSW_TXHDR_LEN`, versions 0 and 1, Ethernet control/data values, Ethernet protocol value, egress traffic classes, RDQ values, CPU signature constants, EMAD markers, and data/control packet type values.

## Control Flow
The file contains no runtime control flow. Callers use generated item accessors to pack or unpack transmit headers before submitting packets to mlxsw core transport.

## Dependencies
It relies on the `MLXSW_ITEM32` macro infrastructure from mlxsw item definitions included before or around this header by users. The field offsets and values depend on the hardware TX header ABI.

## Integration Points
Core packet transmit paths use these fields to distinguish EMAD/control traffic from data traffic, target local ports or multicast IDs, request FID-based forwarding, and mark packets as router-originated. Register or transport code consuming the header must agree on `MLXSW_TXHDR_LEN`.

## Risks
Bit offsets and enum values are hardware ABI. Incorrect version, protocol, SWID, type, or FID validity fields can cause packets to be dropped, misrouted, or interpreted as control traffic. The header assumes 32-bit item packing semantics and big/little-endian handling delegated to `MLXSW_ITEM32`.

## Test/Build Signals
Compile-time signal is successful generation/use of item accessors. Runtime signals include successful EMAD/control packet delivery, data packet forwarding via CPU port, correct FID-based forwarding when `fid_valid` is set, and no malformed TX header errors from hardware.
