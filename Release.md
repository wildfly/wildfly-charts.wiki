# Release the Helm Charts for WildFly

Helm Charts for WildFly are released using a GitHub action.

# Prerequisites

* When a new version of the charts must be released, make sure that their `AppVersion` has been bumped to the version to be released.

# Release process

Push the `main` branch to the `release` branch to trigger the release process

```
$ git push upstream main:release
```

This will trigger the GitHub action that will release the Charts and publish them to https://wildfly.github.io/wildfly-charts/

# Post release verification:

## GitHub Releases page

Check that the releases are listed on the [GitHub Releases page](https://github.com/wildfly/wildfly-charts/releases).

## Chart repository for WildFly

Check that the releases are available from the https://wildfly.github.io/wildfly-charts/ repository.

If this repository was not added to Helm yet, you need to add it with:

```
$ helm repo add wildfly https://wildfly.github.io/wildfly-charts/
```

To get the released charts, you just need to update the helm repository list with:

```
$ helm repo up
```

This should show that the `wildfly` chart repository has been updated and the `wildfly` and `wildfly-common` charts have been updated to the released versions:

```
$ helm search repo wildfly
```