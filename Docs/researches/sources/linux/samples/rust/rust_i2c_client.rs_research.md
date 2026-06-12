# Research: sources/linux/samples/rust/rust_i2c_client.rs

## Purpose
Demonstrate manual registration of an I2C client from a Rust platform driver.

## Important APIs/Data Structures
`SampleDriver` stores a platform parent reference and a devres-managed `i2c::Registration`. Constants define adapter index `0`, client address `0x30`, and `BOARD_INFO` with type `rust_driver_i2c`.

## Control Flow
Platform probe logs startup, gets I2C adapter 0, and creates an I2C registration tied to the platform device. Unbind logs removal.

## Dependencies
Requires Rust, platform bus support, and built-in I2C support with adapter index 0 present.

## Integration Points
Connects platform-device lifetime to dynamically registered I2C client lifetime.

## Risks
Hard-coded adapter index and address can conflict with real systems. Probe fails if adapter 0 is absent.

## Test/Build Signals
Builds with `CONFIG_SAMPLE_RUST_I2C_CLIENT`; runtime signs are platform probe logs and an I2C client matching `rust_driver_i2c`.
