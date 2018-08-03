# Installation guide

TransMock is now available as a set of NuGet packages (since version 1.3) and this is the only supported way to install it. In order to install it you need to add the package TransMock.Framework to your test project containing the integration tests. You do this either through the NPM's UI or by typing the following command in the Package manager console:

```powershell
Install-Package TransMock.Framework
```

This package contains references to several other packages:
* TransMock.Adapter - this package contains only the mock adapter and is intended for stand alone deployment of the adapter on for instance a build server
* BizUnit.Core and BizUnit.TestSteps - this is the BizUnit framework

In addition there is a third package for TransMock that is not referenced by the TransMock.Framework package:
* TransMock.TestUtils - this package contains the utils assembly that allows for testing dynamic send ports. It should be added to your projects containing orchestrations which use dynamic send ports.

## Upgrade guide

Any time a new version of the framework is released the NPM is letting you know so that you can update whenever desired.