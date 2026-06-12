# Research: sources/linux/drivers/net/ethernet/aquantia/atlantic/aq_drvinfo.h

## Purpose
Declares the Atlantic driver-information initialization hook used to register optional firmware/hardware information such as hwmon temperature channels.

## Important APIs/Data Structures
Forward-declares `struct net_device` and declares `int aq_drvinfo_init(struct net_device *ndev);`. The implementation is feature-conditional in `aq_drvinfo.c`, but the caller sees one stable API.

## Control Flow
The header has no executable control flow. It allows initialization code to call `aq_drvinfo_init` without knowing whether hwmon support compiles to a real registration function or a success stub.

## Dependencies
Minimal dependency surface: only requires a forward declaration, leaving heavy includes in the C file.

## Integration Points
Included by Atlantic initialization code that wants to expose device information. It isolates optional hwmon implementation details from the rest of the driver.

## Risks
The API returns an error, so callers must decide whether hwmon registration failure should fail device probe or be tolerated. Signature drift between header and implementation would break the driver build.

## Test/Build Signals
Compilation with both HWMON enabled and disabled verifies the stable declaration. Runtime validation belongs to `aq_drvinfo.c`: successful init and optional hwmon sysfs visibility.
