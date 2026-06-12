# Research: sources/linux/arch/mips/sgi-ip22/Makefile

## Purpose
Acts as the Kbuild manifest that decides which platform objects are linked for this directory. It is the build-time contract that turns configuration choices into concrete linked objects such as obj-y	+= ip22-mc.o ip22-hpc.o ip22-int.o ip22-time.o ip22-nvram.o \; obj-$(CONFIG_SGI_IP22) += ip22-berr.o; obj-$(CONFIG_SGI_IP28) += ip28-berr.o.

## Important APIs/Data Structures
The important build surface is obj-y	+= ip22-mc.o ip22-hpc.o ip22-int.o ip22-time.o ip22-nvram.o \; obj-$(CONFIG_SGI_IP22) += ip22-berr.o; obj-$(CONFIG_SGI_IP28) += ip28-berr.o; obj-$(CONFIG_EISA)	+= ip22-eisa.o. Those lines define which compilation units become part of the built-in platform image and which ones stay conditional on Kconfig.

## Control Flow
Kbuild reads the `obj-y` and `obj-$(CONFIG_...)` assignments, enters this directory when the parent configuration allows it, and then links the selected objects in the order declared here.

## Dependencies
Direct dependencies include `local platform headers`. The manifest is coupled to Kbuild, to the exact source filenames listed in its `obj-*` clauses, and to the `CONFIG_*` symbols guarding conditional objects.

## Integration Points
This file integrates with the rest of the kernel because it is the point where the platform directory joins the architecture link graph.

## Risks
A bad object list can silently drop mandatory support code or link incompatible platform objects together.

## Test/Build Signals
The build signal is straightforward: the expected objects from the `obj-*` lines should appear in architecture build logs and link into `vmlinux`. Runtime confidence comes only from the objects that this manifest enables.
