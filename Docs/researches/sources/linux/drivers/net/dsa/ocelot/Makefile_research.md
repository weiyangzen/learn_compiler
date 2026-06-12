# Research: sources/linux/drivers/net/dsa/ocelot/Makefile

## Purpose

This Makefile maps the Ocelot/Felix Kconfig symbols to kernel module objects and declares the source object composition for the shared library and concrete drivers.

## Important APIs/Data Structures

- `obj-$(CONFIG_NET_DSA_MSCC_FELIX_DSA_LIB) += mscc_felix_dsa_lib.o`: builds the shared Felix DSA library.
- `obj-$(CONFIG_NET_DSA_MSCC_FELIX) += mscc_felix.o`: builds the PCI Felix/VSC9959 driver.
- `obj-$(CONFIG_NET_DSA_MSCC_OCELOT_EXT) += mscc_ocelot_ext.o`: builds the external Ocelot platform/MFD child driver.
- `obj-$(CONFIG_NET_DSA_MSCC_SEVILLE) += mscc_seville.o`: builds the Seville driver, although its source is outside this work item.
- Composite object assignments map modules to source objects: `felix.o`, `felix_vsc9959.o`, `ocelot_ext.o`, and `seville_vsc9953.o`.

## Control Flow

There is no runtime control flow. Build flow is controlled by Kconfig-expanded `obj-*` variables. When a symbol is `y` or `m`, kbuild includes the corresponding composite object and compiles the listed `*-objs`.

## Dependencies

This file depends on the Kconfig symbols declared in the companion `Kconfig`. It assumes source files named by the object lists are present in the same directory and that selected dependencies from Kconfig satisfy external symbol references during linking.

## Integration Points

- `mscc_felix_dsa_lib-objs := felix.o` provides shared symbols such as `felix_register_switch()`, `felix_port_to_netdev()`, and `felix_netdev_to_port()`.
- `mscc_felix-objs := felix_vsc9959.o` builds the PCI front end that calls into the shared library.
- `mscc_ocelot_ext-objs := ocelot_ext.o` builds the platform front end that also calls into the shared library.
- The Makefile integrates directly with kernel kbuild and the local Kconfig menu.

## Risks

- If a concrete driver is built without the shared library selected, link errors would occur; Kconfig selections are expected to prevent this.
- Object/module names are part of module identity and dependency expectations, so renaming them affects userspace module loading and dependency metadata.
- The file includes `seville_vsc9953.o`, which is not part of the requested source set; changes to shared interfaces can still affect that module.

## Test/Build Signals

- `CONFIG_NET_DSA_MSCC_FELIX_DSA_LIB=m` should produce `mscc_felix_dsa_lib.ko`.
- `CONFIG_NET_DSA_MSCC_FELIX=m` should produce `mscc_felix.ko` from `felix_vsc9959.o` and depend on the shared library.
- `CONFIG_NET_DSA_MSCC_OCELOT_EXT=m` should produce `mscc_ocelot_ext.ko` from `ocelot_ext.o` and depend on the shared library.
- Built-in configurations should link the same objects into vmlinux without duplicate symbol definitions.
