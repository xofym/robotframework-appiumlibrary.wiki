checkout la branche [https://github.com/xofym/robotframework-appiumlibrary/tree/feature/update_dependencies](https://github.com/xofym/robotframework-appiumlibrary/tree/feature/update_dependencies)

* builder avec `python setup.py install`
* tester avec `python setup.py test`
* vérifier que la version est bien déployée avec  `pip list | grep robotframework-appiumlibrary`
* version attendue : **1.5.0.7**
> Android only : 
rajouter `allowTestPackages="true"` a la fin du keyword Open Application