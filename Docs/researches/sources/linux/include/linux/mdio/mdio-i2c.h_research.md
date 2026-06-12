# Research: sources/linux/include/linux/mdio/mdio-i2c.h

## Purpose
Declares an MDIO-over-I2C bridge allocator for hardware that exposes MDIO operations through an I2C adapter.

## Important APIs/Data Structures
- `enum mdio_i2c_proto` selects no protocol, Marvell Clause 22, Clause 45, or RollBall protocol framing.
- `mdio_i2c_alloc()` creates an `mii_bus` bound to a parent device, I2C adapter, and selected protocol.

## Control Flow
A bridge or SFP-related driver calls `mdio_i2c_alloc()`, registers the returned `mii_bus`, and the MDIO core uses protocol-specific I2C transactions for PHY register access.

## Dependencies
Forward-declares `struct device`, `struct i2c_adapter`, and `struct mii_bus`; implementation depends on I2C and MDIO core code.

## Integration Points
Connects I2C-accessible PHY management paths with the generic MDIO/PHY stack. Protocol selection lets multiple vendor bridge encodings share a single allocator interface.

## Risks
Selecting the wrong protocol yields valid I2C transfers with invalid MDIO semantics. Bus lifetime must follow parent and adapter lifetime. Clause 45 support depends on protocol capability.

## Test/Build Signals
Build coverage comes from I2C-MDIO bridge users. Runtime signals include PHY discovery through I2C, Clause 22/45 register access where supported, and clean unregister on adapter removal.
