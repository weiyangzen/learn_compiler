# Research: sources/linux/samples/qmi/Makefile

## Purpose
Build the sample in-kernel QMI client when `CONFIG_SAMPLE_QMI_CLIENT` is enabled.

## Important APIs/Data Structures
The only build declaration is `obj-$(CONFIG_SAMPLE_QMI_CLIENT) += qmi_sample_client.o`, tying the Kconfig symbol to the module object.

## Control Flow
Kbuild evaluates the config symbol and includes `qmi_sample_client.o` in the build as built-in or modular according to the symbol value.

## Dependencies
Depends on the surrounding kernel Kbuild system and a Kconfig entry defining `CONFIG_SAMPLE_QMI_CLIENT`.

## Integration Points
Connects the QMI sample source file to the kernel samples build.

## Risks
No local dependency checks are expressed here; missing QMI/QRTR support must be handled by Kconfig elsewhere.

## Test/Build Signals
Successful build produces `qmi_sample_client.o` or a module when the config is selected.
