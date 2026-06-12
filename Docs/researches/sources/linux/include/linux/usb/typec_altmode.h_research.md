# Research: sources/linux/include/linux/usb/typec_altmode.h

## Purpose
Provides the device-model interface for USB Type-C alternate modes. It defines how port, partner, and cable plug alternate-mode devices expose SVID/mode/VDO data and how alternate-mode drivers bind, enter, exit, and receive attention notifications.

## Important APIs/Data Structures
Important types are `typec_altmode`, `typec_altmode_ops`, `typec_cable_ops`, and `typec_altmode_driver`. Helpers include driver data accessors, partner and plug lookup, orientation/data-role helpers, `typec_match_altmode`, mode-entry functions, cable plug entry functions, and driver registration macros.

## Control Flow
The Type-C core creates altmode devices after discovery. A `typec_altmode_driver` matches through an id table, calls `enter`, `exit`, or `attention` through the ops supplied by the port or cable object, and may query peer altmodes or plug altmodes. Modal state values distinguish generic USB operation from vendor alternate-mode states.

## Dependencies
Includes `linux/mod_devicetable.h`, `linux/usb/typec.h`, and `linux/device.h`. It depends on the Type-C bus device types, USB PD VDM command definitions from the broader Type-C stack, and the kernel module driver model.

## Integration Points
Used by DisplayPort, Thunderbolt, and vendor altmode drivers as the binding layer above Type-C discovery. It integrates directly with `typec.h` registration routines and with mux or retimer drivers that react to active altmode state.

## Risks
Incorrect SVID/mode matching or plug index use can bind the wrong driver or address the wrong SOP prime target. Altmode callbacks may be absent or fail, and VDO payloads are protocol-specific, so drivers must validate peer capabilities before changing routing.

## Test/Build Signals
Compile signals are altmode driver builds and module registration. Runtime signals include driver probe on altmode devices, successful enter/exit sequencing, attention handling, and correct partner/plug references during cable-aware altmode tests.
