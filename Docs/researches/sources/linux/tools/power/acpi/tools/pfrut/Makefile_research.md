# Research: sources/linux/tools/power/acpi/tools/pfrut/Makefile

## Purpose

This Makefile builds and installs the `pfrut` Platform Firmware Runtime Update utility and its man page.

## Important APIs and Data Structures

It sets `TOOL = pfrut`, `TOOL_OBJS = pfrut.o`, adds `-luuid`, includes shared ACPI config/rules, and defines `EXTRA_INSTALL` and `EXTRA_UNINSTALL` hooks for the man page.

## Control Flow

Common rules compile and link the tool; install runs the binary installation and `install-man`; uninstall removes the binary and `pfrut.8` man page.

## Dependencies

It depends on libuuid, shared ACPI make files, the local `pfrut.c`, and `man/pfrut.8` relative to `srctree`.

## Integration Points

It plugs the firmware update tool into the ACPI aggregate build and packaging flow.

## Risks

A missing libuuid or missing generated kernel header macro for `PFRUT_HEADER` prevents compilation. Man-page paths depend on the shared `srctree` calculation.

## Test and Build Signals

Signals include successful link with `-luuid`, install of both binary and man page, and clean uninstall removing both artifacts.
