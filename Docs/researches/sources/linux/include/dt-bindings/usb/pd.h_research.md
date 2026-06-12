# Research: sources/linux/include/dt-bindings/usb/pd.h

## Purpose
Defines device-tree USB Power Delivery constants and bitfield builders for USB Power Delivery PDO, APDO, RDO, VDO, and SVDM encodings. It lets DTS files describe Type-C/PD source, sink, cable, alternate-mode, and VDM capabilities in the kernel PD encoding.

## Important APIs/data structures
The header exposes PD bitfield macros such as `PDO_TYPE_FIXED`, `PDO_TYPE_BATT`, `PDO_TYPE_VAR`, `PDO_TYPE_APDO`, `PDO_TYPE_SHIFT`, `PDO_TYPE_MASK`, `PDO_TYPE`, `PDO_VOLT_MASK`, `PDO_CURR_MASK`, `PDO_PWR_MASK`, `PDO_FIXED_DUAL_ROLE`, `PDO_FIXED_SUSPEND`, `PDO_FIXED_HIGHER_CAP`, `PDO_FIXED_EXTPOWER`. These include PDO/RDO/VDO/SVDM field masks, shifts, and constructor macros, so the macros are both symbolic IDs and value encoders.

## Control flow
There is no runtime control flow. DTS authors use the constructor macros to compose literal PD objects; the device-tree compiler records the values, and Type-C/PD drivers later decode the same bit layout.

## Dependencies
Self-contained preprocessor header with only include guards and macro definitions; no runtime library or kernel object dependency is introduced by including it.

## Integration points
Integrated by Type-C connector, TCPM, and alternate-mode descriptions that place these encoded values in PD-related device-tree properties.

## Risks
The constructors mask and shift values but do not validate electrical policy; incorrect voltage/current units or VDO bit placement can describe unsafe or unsupported PD capabilities. Numeric encodings are ABI-like for DTS files.

## Test/build signals
Build signals are successful preprocessing by DTS and C consumers, with undefined-macro errors catching missing includes or misspelled constants. Runtime signals are provider-driver probe success and correct hardware behavior when the referenced IDs are exercised.
