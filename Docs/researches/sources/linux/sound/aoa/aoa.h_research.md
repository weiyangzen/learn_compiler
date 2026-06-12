# Research: sources/linux/sound/aoa/aoa.h

## Purpose
Declares the central Apple Onboard Audio codec, fabric, card, and helper interfaces.

## Important APIs/Data Structures
Defines `struct aoa_codec`, `struct aoa_fabric`, `struct aoa_card`, registration helpers `aoa_codec_register()`, `aoa_fabric_register()`, unlink/unregister helpers, ALSA helper APIs, and exported GPIO method pointers.

## Control Flow
As a header, it establishes contracts: codecs register with init/exit callbacks, a single fabric discovers and attaches codecs, and codecs receive soundbus/gpio/connection information before initialization.

## Dependencies
Depends on ALSA core/control headers, Linux modules, AOA GPIO definitions, and AOA soundbus declarations.

## Integration Points
Shared across AOA core, codecs, fabric layout, and soundbus-facing code; it is the main internal API for assembling Apple audio devices.

## Risks
The fabric owns initialization of codec fields such as `soundbus_dev`, `gpio`, and `connected`; codecs must not assume those before attach. Module ownership and reference management are part of the contract.

## Test/Build Signals
Compile signal is all AOA submodules agreeing on these structures. Runtime signal is successful fabric-codec attachment and ALSA control/card creation.
