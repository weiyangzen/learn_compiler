# Research: sources/linux/drivers/misc/bcm-vk/Kconfig

## Purpose
Defines configuration options for the Broadcom VK accelerator host driver and optional VK TTY ports.

## Important APIs/Data Structures
`CONFIG_BCM_VK` is a tristate option requiring `PCI_MSI`. `CONFIG_BCM_VK_TTY` is a bool depending on `TTY` and `BCM_VK`, enabling console-style tty devices for VK cards.

## Control Flow
No runtime flow exists. Config selections determine whether the PCI misc driver is built and whether tty support is compiled into the composite object.

## Dependencies
The main driver depends on PCI MSI/MSI-X support. TTY support depends on the kernel TTY subsystem and the main VK driver.

## Integration Points
Feeds the local Makefile. When enabled, userspace gets `/dev/bcm-vk.N` devices, and with TTY support also gets VK tty device nodes.

## Risks
The help text describes broad offload use but not required firmware files, BAR layout, or message queue dependencies. Enabling TTY changes IRQ allocation requirements and compiled struct layout through `BCM_VK_NUM_TTY`.

## Test/Build Signals
Configuration tests should verify `BCM_VK` is hidden without `PCI_MSI`, `BCM_VK_TTY` is hidden without `TTY`, and both module and built-in builds link successfully.
