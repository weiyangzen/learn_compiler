# Research: sources/linux/drivers/iio/adc/fsl-imx25-gcq.c

## Purpose
This driver exposes the i.MX25 Generic Conversion Queue connected to the i.MX25 ADC as an IIO direct-mode voltage ADC. It supports touchscreen-related inputs and auxiliary channels with per-channel reference configuration from firmware.

## Important APIs and Data Structures
`struct mx25_gcq_priv` stores the queue regmap, completion, shared parent clock, IRQ, up to four reference regulators, cached per-channel reference millivolts, and a mutex for serialized reads. `mx25_gcq_channels` defines eight voltage channels. `mx25_gcq_regconfig` describes a 32-bit MMIO regmap with 4-byte stride.

## Control Flow
Probe allocates the IIO device, maps the queue registers, initializes regmap and synchronization objects, parses child nodes in `mx25_gcq_setup_cfgs()`, enables any required external reference regulators, enables the parent TSADC clock, requests the queue IRQ, and registers the IIO device. A raw read writes the selected channel configuration into the queue item register, unmasks EOQ IRQ, starts a forced queue run, waits for completion, then reads the FIFO data field. The ISR handles end-of-queue, masks EOQ, completes the wait, stops queue run, and acknowledges all queue status bits.

## Dependencies
The driver depends on the `imx25-tsadc` MFD parent for the shared clock, `regmap-mmio`, firmware properties from `dt-bindings/iio/adc/fsl-imx25-gcq.h`, optional regulators for external references, and platform IRQ/MMIO resources.

## Integration Points
The OF compatible is `fsl,imx25-gcq`. Child nodes provide `reg`, `fsl,adc-refp`, and `fsl,adc-refn`. Scale is per-channel and based on either the internal 2.5 V reference or regulator voltage for XP, YP, or external references.

## Risks
The driver does not own the clock and uses a custom cleanup action for the parent clock. Reference regulator setup is lazy and tied to child-node reference choices. Queue state is global, so `priv->lock` is required to avoid interleaved command, wait, and FIFO read sequences. A conversion timeout leaves error reporting to userspace after the queue has been triggered.

## Test and Build Signals
Build requires the i.MX25 TSADC MFD header, IIO, regmap, regulator, clock, and firmware property APIs. Runtime checks include valid child-node parsing, enabled reference regulators, EOQ IRQ completion, raw reads returning 12-bit values, and scale matching the selected reference source.
